# Festive Skies API

Author: THEFricadelle. Applies to Festive Skies 1.1.0 for Minecraft 1.21.1 (NeoForge).

- [English](#english)
- [Français](#français)

## English

### 1. What the API is for

Festive Skies runs After Party boss fights once a holiday's main event is over. The public API lets another mod or a
modpack run those fights on demand, at any date, and follow them:

- list the bosses;
- start a fight in the mod's own After Party dimension (lobby, arena, combat hearts, rewards), open to everyone or by
  invitation;
- start a fight at a site of your own world (a flat circular clearing you found or built), on combat hearts or on real
  health;
- stop a fight and read the current one;
- listen to the events of every fight (announce, start, phase, rewards, end);
- change the text the New Year fireworks finale writes in the sky.

**Stability promise.** The API is the package `io.github.thefricadelle.festiveskies.api` and nothing else. Its public
types, methods, record components, enum constants and events keep working across the 1.x versions of the mod; new
constants or methods may be added. Every other class of the jar is internal: it may change or disappear in any
version, and is not covered by this page or by the licence permission in section 13.

Because new enum constants may appear in a later version, a `switch` over `StartResult`, `SiteResult`, `FightOrigin`,
`FightOutcome`, `FightState` or `DamageMode` should keep a `default` branch.

### 2. Requirements and setup

- Minecraft 1.21.1, NeoForge 21.1.250 or later, Java 21.
- Festive Skies 1.1.0 or later, mod id `festiveskies`. It needs GeckoLib (4.9 or later) at run time.
- There is no Maven artifact. Download the official jar from the mod's page, place it in your project (for example
  `libs/festiveskies-1.1.0.jar`) and compile against it as a local file. Never bundle it inside your jar, never
  re-upload it, never publish it to a repository: players install Festive Skies themselves.

`build.gradle` (ModDevGradle):

```groovy
dependencies {
    compileOnly files("libs/festiveskies-1.1.0.jar")
    // Only to run Festive Skies in your own dev client or server:
    // localRuntime files("libs/festiveskies-1.1.0.jar")
    // localRuntime "software.bernie.geckolib:geckolib-neoforge-1.21.1:<a 4.9+ version>"
}
```

`localRuntime` is the configuration of the NeoForge 1.21.1 MDK (`runtimeClasspath.extendsFrom localRuntime`); if your
build has no such configuration, put the two jars in the `mods` folder of your run directory instead.

`src/main/resources/META-INF/neoforge.mods.toml`, replacing `examplemod` with your mod id:

```toml
[[dependencies.examplemod]]
modId = "festiveskies"
type = "optional"        # or "required" if your mod cannot work without it
versionRange = "[1.1.0,)"
ordering = "NONE"
side = "BOTH"
```

With an optional dependency, call the API only when `ModList.get().isLoaded("festiveskies")` is true, and keep every
reference to the API types inside classes that are loaded only in that case.

### 3. Threading and side rules

- Everything runs on the logical server. The client of a player sees the fights but exposes nothing.
- `FestiveSkiesApi.bosses()` and `FestiveSkiesApi.requirements(String)` may be called from any thread once mods are
  loaded.
- `startFight`, `stopFight` and `currentFight` must be called on the server thread (a server tick, a command, a server
  event listener) while a server runs. Anywhere else, or when no server runs, they throw `IllegalStateException`.
- `validateSite` and `startFightAt` never throw for this reason: off the server thread, or with no server, they return
  `SiteResult.WRONG_THREAD`.
- Refusals are result codes, not exceptions: `StartResult` for `startFight`, `SiteResult` for the site methods.
- The only other exceptions come from the records' constructors: `FightOptions` throws `IllegalArgumentException` when
  `leadSeconds` is outside 0 to 3600 (`FightOptions.MAX_LEAD_SECONDS`) and `NullPointerException` for a null damage
  mode; `BossSite` throws `NullPointerException` for a null dimension or centre and `IllegalArgumentException` for a
  negative radius.
- Every event of the API is posted on `NeoForge.EVENT_BUS` (the game bus), on the server thread.
- One fight at a time on the whole server, in the dimension or at a site.

### 4. Listing the bosses

```java
public static List<BossInfo> bosses()
public record BossInfo(String id, String eventId, Component name)
```

`id` is the value every other method takes; `eventId` is the holiday the boss belongs to; `name` is its translated
display name. In 1.1.0 the list holds:

| `id` | `eventId` | Boss |
|---|---|---|
| `snowman` | `christmas` | the Christmas boss |
| `midnight_clock` | `new_years_eve` | the New Year's Eve boss |

Read the list rather than hard-coding it: a boss is listed only while its holiday is part of the mod.

### 5. Starting, stopping and reading a fight

```java
public static StartResult startFight(String bossId, int leadSeconds)
public static StartResult startFight(String bossId, FightOptions options)
public static boolean stopFight()
public static Optional<FightSnapshot> currentFight()
```

`startFight` announces a fight in the After Party dimension. It starts after the lead time, whatever the date and
whether the boss's holiday is on. During the lead time players join with `/festive afterparty join` (or the link in
chat) and wait in the lobby; then they fight the boss in its arena with the same combat hearts and rewards as a holiday
fight. Rewards count against the server setting `afterParty.rewardsPerPlayer` (default 1) for the boss's holiday and
the current year, as for any other fight. `startFight(bossId, leadSeconds)` is `startFight(bossId,
FightOptions.open(leadSeconds))`.

`stopFight()` ends the current fight now, whatever its stage, sends its players home and fires `Ended` with
`FightOutcome.CANCELLED`. It returns `false` when there was no fight.

`currentFight()` returns a picture taken at the call; it does not follow the fight afterwards.

#### FightOptions

```java
public record FightOptions(int leadSeconds, boolean broadcast, Set<UUID> invited, DamageMode damageMode)
public FightOptions(int leadSeconds, boolean broadcast, Set<UUID> invited)   // DamageMode.COMBAT_HEARTS
public FightOptions withDamageMode(DamageMode mode)
public static FightOptions open(int leadSeconds)                              // broadcast, anyone may join
public static FightOptions invitation(int leadSeconds, Collection<UUID> players)  // not broadcast, only them
public static final int MAX_LEAD_SECONDS = 3600;
```

| Component | Meaning |
|---|---|
| `leadSeconds` | seconds between the announcement and the start, 0 to 3600 |
| `broadcast` | `true`: the announcement, the reminders and the join link go to every player of the server; `false`: only to the invited players and the fighters. Ignored at a site |
| `invited` | the players allowed to join; empty means anyone may join |
| `damageMode` | `COMBAT_HEARTS` (default) or `REAL`, see section 7 |

#### StartResult

| Constant | Meaning |
|---|---|
| `STARTED` | the fight is announced; it starts at the end of the lead time |
| `UNKNOWN_BOSS` | no boss has this id |
| `DISABLED` | the After Party is switched off (`afterParty.enabled`) |
| `NO_DIMENSION` | the After Party dimension is missing (its datapack is disabled) |
| `BUSY` | another fight is on |
| `CANCELLED` | a listener of `BossFightEvent.Announce` refused the fight |

The checks run in the order of this table, which is not the declaration order of the enum constants. `started()` is true only for `STARTED`.

#### FightSnapshot

```java
public record FightSnapshot(long fightId, String bossId, FightOrigin origin, FightState state,
                            int secondsBeforeStart, Set<UUID> fighters, float bossHealth, int phase,
                            ResourceKey<Level> dimension, BlockPos centre, int radius, boolean atSite,
                            DamageMode damageMode)
```

| Component | Meaning |
|---|---|
| `fightId` | number of the fight, unique on this world (the same as `getFightId()` of the events) |
| `bossId`, `origin` | the boss and who asked for the fight |
| `state` | `PREPARING` (lead time), `LAUNCHING` (lead time over, fighters on their way to the arena), `RUNNING` (the boss is out), `ENDING` (the boss is beaten, the winners stay a moment) |
| `secondsBeforeStart` | seconds left while `PREPARING`, else 0 |
| `fighters` | the fighters now, including disconnected ones whose place is kept |
| `bossHealth` | health left in the boss's current bar, 0 to 1 (1 before the boss appears, 0 once beaten) |
| `phase` | the boss's current phase or bar, 0 first |
| `dimension`, `centre`, `radius` | where the fight circle is: the floor block under its middle and its radius in blocks |
| `atSite` | `true` for a fight started with `startFightAt` |
| `damageMode` | how the fighters are hurt |

A site fight has no lobby and no dome: it goes from `PREPARING` straight to `RUNNING`.

#### FightOrigin

`HOLIDAY` (the holiday itself), `EXTRA_TIME` (a time set in `afterParty.extraTimes`), `COMMAND` (`/festive afterparty
start`, also from datapacks, functions and command blocks), `ADMIN_MENU`, `RESPAWN` (the fight comes back after a
victory or a wipe, `afterParty.respawnAfter*`), `API` (any call of `FestiveSkiesApi`).

### 6. Fights at a custom site

```java
public static Optional<BossRequirements> requirements(String bossId)
public static SiteResult validateSite(String bossId, BossSite site)
public static SiteResult startFightAt(String bossId, BossSite site, FightOptions options)
```

A site is a place outside the After Party dimension where the boss is fought: a flat circular clearing. Check it with
`validateSite` (nothing is started), then start the fight with `startFightAt`, which validates it again.

#### BossSite

```java
public record BossSite(ResourceKey<Level> dimension, BlockPos centreFloor, int radius, List<BlockPos> braziers)
public static BossSite of(ServerLevel level, BlockPos centreFloor, int radius)
public static BossSite of(ServerLevel level, BlockPos centreFloor, int radius, List<BlockPos> braziers)
```

- `centreFloor`: the floor block under the middle of the circle; players stand on top of it.
- `radius`: the radius of the free circle you offer. It must reach the boss's radius; a larger value is accepted, and
  the fight always uses the boss's own radius around the centre.
- `braziers`: the floor blocks under the braziers (the snowman only), or empty.

#### BossRequirements

```java
public record BossRequirements(String bossId, int radius, int headroom, int braziers, List<Vec3> props,
                               int unevenPercent)
```

Values in 1.1.0:

| Boss | `radius` | `headroom` | `braziers` | `props` | `unevenPercent` |
|---|---|---|---|---|---|
| `snowman` | 24 | 16 | 4 | 4 points (its default braziers) | 2 |
| `midnight_clock` | 24 | 16 | 0 | 3 points (its winding keys) | 2 |

`props` are offsets from the point standing on top of the centre's floor block, where the boss sets its fixed props;
keep them clear if you decorate the site. Read the values from `requirements` rather than copying this table.

#### What a valid site is

- **Floor.** Every column of the circle (every block whose horizontal distance to the centre is at most the boss's
  radius) has a solid top at the height of `centreFloor`: a block with a collision box at least three quarters of a
  block high and no fluid. A column may instead be one block off: a dip (the solid top one block lower, with nothing
  in the way at the centre's height) or a step (one solid block standing on the floor). At most `unevenPercent`
  percent (2 %) of the columns may be off.
- **Headroom.** Above the floor, `headroom` (16) blocks are free in every column of the circle. A block blocks when it
  holds a fluid or has a collision box higher than a quarter of a block: grass, flowers, carpets and thin snow layers
  are fine, a tree, a wall or a slab is not. The floor block and the 16 blocks above it must fit inside the build
  height of the level.
- **Chunks.** Every chunk of the square of the boss radius plus 4 blocks around the centre, rounded out to whole
  chunks, is loaded (the margin outside the circle is where players are set down).
- **Braziers** (snowman only). Either no positions, and the snowman puts its four braziers at the four cardinal points,
  or exactly 4 distinct positions. Each one is at least 4 blocks from the centre and at most 22 blocks from it (2
  blocks inside the edge of the 24-block circle), at the same height as `centreFloor`, on a solid block with nothing
  standing on it. For the clock, give no positions: any list given to a boss without braziers fails with
  `BRAZIER_COUNT`.

#### SiteResult, in the order of the checks

| Constant | Returned when |
|---|---|
| `VALID` | `validateSite`: the site suits the boss |
| `STARTED` | `startFightAt`: the fight is announced at the site |
| `WRONG_THREAD` | not on the server thread, or no server runs |
| `UNKNOWN_BOSS` | no boss has this id |
| `BUSY` | another fight is on |
| `DISABLED` | the After Party is switched off (`afterParty.enabled`) |
| `LEVEL_NOT_LOADED` | the site's level is not loaded on this server |
| `RESERVED_DIMENSION` | the site is in the After Party dimension: use `startFight` instead |
| `TOO_SMALL` | `site.radius()` is below the boss's radius |
| `CHUNKS_NOT_LOADED` | a chunk of the square of radius plus 4 blocks around the centre (whole chunks) is not loaded |
| `NO_HEADROOM` | a block stands in the headroom, or the headroom passes the top (or the floor the bottom) of the level |
| `FLOOR_NOT_SOLID` | a column has no solid floor at the centre's height or one block below (a hole, a fluid) |
| `FLOOR_UNEVEN` | more than `unevenPercent` percent of the columns are one block off |
| `BRAZIER_COUNT` | positions are given, but not exactly `braziers()` of them, or one twice |
| `BRAZIER_OUTSIDE` | a brazier is closer than 4 blocks to the centre or closer than 2 blocks to the edge |
| `BRAZIER_NOT_ON_FLOOR` | a brazier is not at the centre's floor height, not on a solid block, or has a block on it |
| `CANCELLED` | `startFightAt` only: a listener of `BossFightEvent.Announce` refused the fight |

`ok()` is true for `VALID` and `STARTED`. `validateSite` runs every check of `startFightAt` that comes before the
`Announce` event, in the same order, so a site that validates would start at once, all else equal. The floor scan
tests floor and headroom column by column, so `NO_HEADROOM` and `FLOOR_NOT_SOLID` come in the order of the first
faulty column. `validateSite` cannot promise the start: a fight may begin, the config or the site's blocks and chunks
may change between the two calls, and an `Announce` listener may still refuse the start (`CANCELLED`).

#### Who becomes a fighter

- During the lead time, the players near the circle (in the site's level, within about twice the radius, and allowed
  by `invited`) see the countdown and the edge of the circle. `options.broadcast()` is ignored; nobody is teleported.
- When the lead time ends, every player inside the circle becomes a fighter where they stand: within the radius, from
  just under the floor up to the containment ceiling, alive, not a spectator, not sleeping, in `invited` when it is
  not empty, up to `afterParty.maxPlayers` (default 20). With fewer than `afterParty.minPlayers` (default 1) the fight
  is cancelled.
- While the boss is out, an allowed player who walks into the circle joins when `afterParty.lateEntry` is on (default).
  A player knocked out, or dead in `REAL` mode, cannot enter again.
- A fighter who logs out or changes dimension is out of the fight. With `afterParty.containment` on (default), the
  fighters are held inside the circle; with it off, a fighter more than 8 blocks past the edge is out.
- Players out of the fight (out of combat hearts, leaving, at the end) are set down just outside the circle.

#### Guarantees at a site

- No block is placed, broken or changed. The ice patches and ground marks are drawn by the clients; the boss and its
  props are entities, removed whatever the way the fight ends, and never saved with the world.
- No chunk is ever force loaded.
- The fight is cancelled (`FightOutcome.CANCELLED`) when the chunks of the circle are not ticking at the end of the
  lead time, or stop ticking for two checks in a row while the boss is out (one check a second), or when no fighter is
  inside the circle for five seconds while the boss is out.
- A site fight never comes back by itself: `afterParty.respawnAfter*` applies to the arena only.

### 7. Damage modes

`FightOptions.damageMode()` applies to every fight started through the API, in the arena or at a site. Holiday,
command and admin menu fights always use `COMBAT_HEARTS`.

- `COMBAT_HEARTS` (default): the arena rules. Every hurt goes to a separate bar of combat hearts, the real health stays
  full, nobody dies or loses anything (items, durability, experience). A fighter at zero is out of the fight. The
  bosses were tuned for this mode.
- `REAL`: vanilla health. The boss's blows and everything else deal real damage, a fighter can die and drops what the
  world's rules say, armour and tools wear out. A fighter who dies is out of the fight and cannot enter it again. The
  bosses hit as hard as on combat hearts: plan the gear, or the stakes, accordingly.

### 8. Events

All events are posted on `NeoForge.EVENT_BUS`, on the server thread, for every fight whatever its origin. Listen to the
concrete nested classes; the abstract bases `BossFightEvent` and `BossFightEvent.OfFight` cannot be listened to. A
listener that throws is logged and does not break the fight, but the other listeners of that event may then be
skipped. Never start or stop a fight from inside an `Announce` listener.

Every `BossFightEvent` has `getBossId()` and `getOrigin()`; every event except `Announce` also has `getFightId()`.

| Event | When | Extra data | Cancellable or mutable |
|---|---|---|---|
| `BossFightEvent.Announce` | a fight is about to be announced, after the mod's own checks (enabled, dimension, no other fight; for a site, the whole validation) | `getLeadSeconds()` | cancellable (`setCanceled(true)`): the caller gets `CANCELLED` and nothing is sent to the players |
| `BossFightEvent.Started` | the boss has just appeared, in its arena or at the site | `getFighters()` (`Set<UUID>`) | no |
| `BossFightEvent.PhaseChanged` | the boss goes from one phase or health bar to the next | `getPreviousPhase()`, `getPhase()` (0 first) | no |
| `BossFightEvent.Rewards` | after a victory, once per winner about to receive the boss's rewards (rolled from its loot table, after the per-player limit is checked) | `getPlayer()` (`ServerPlayer`), `getItems()` | the list is mutable: add, remove or replace stacks; what is left is given |
| `BossFightEvent.Ended` | the fight is over and removed; its players are already home (arena) or set down beside the circle (site) | `getOutcome()`, `getParticipants()` (every player who joined, knocked out and departed ones included) | no |
| `FinaleTextEvent` | see section 9 | `getYear()`, `getText()` | `setText(String)` |

`FightOutcome`: `VICTORY` (the boss was beaten; `Ended` comes when the winners leave, after `Rewards`), `DEFEAT` (no
fighter left while the boss was standing: in the arena, every fighter was knocked out or left; at a site, every fighter
is gone and at least one was knocked out), `CANCELLED` (stopped by a command or the API, too few players at the start,
the server stopping, an error in the fight; at a site also every fighter left without a knock-out, nobody in the circle
for five seconds, or its chunks stopped ticking).

Order in a normal fight: `Announce`, then after the lead time `Started`, then `PhaseChanged` at each new phase, then on
a victory one `Rewards` per winner, then `Ended`. A cancelled `Announce` fires nothing else. A fight stopped or
cancelled before the boss appears fires `Announce` then `Ended` with `CANCELLED`, without `Started`. `Ended` fires
exactly once for every fight that was announced.

### 9. The New Year finale text

```java
public final class FinaleTextEvent extends Event {
    public int getYear()
    public String getText()
    public void setText(String text)
}
```

Posted when the New Year fireworks finale is planned, and when an operator previews the text shell with `/festive
fireworks year`. `getYear()` is the year that begins. `getText()` starts as the server setting `newYear.finaleText`
(default `{year}`, at most 64 characters in the config) with `{year}` already replaced. `setText` takes any non-null
text, which may contain `{year}` again. The result is then drawn with the mod's dot font:

- letters in capitals, accents folded;
- only capitals A to Z, digits, space, `! ? . - + ' & :` and a heart; other characters are skipped;
- at most 12 characters, spaces included, cut at a word when possible;
- up to 6 characters on one line, beyond that two lines split at the space nearest the middle;
- the year when nothing is left.

### 10. Examples

A reward on victory, and an extra stack in the boss's rewards:

```java
import io.github.thefricadelle.festiveskies.api.BossFightEvent;
import io.github.thefricadelle.festiveskies.api.FightOutcome;
import java.util.UUID;
import net.minecraft.server.MinecraftServer;
import net.minecraft.server.level.ServerPlayer;
import net.minecraft.world.item.ItemStack;
import net.minecraft.world.item.Items;
import net.neoforged.bus.api.SubscribeEvent;
import net.neoforged.fml.common.EventBusSubscriber;
import net.neoforged.neoforge.server.ServerLifecycleHooks;

@EventBusSubscriber(modid = "examplemod")
public final class BossRewards {
    @SubscribeEvent
    public static void onEnded(BossFightEvent.Ended event) {
        if (event.getOutcome() != FightOutcome.VICTORY) {
            return;
        }
        MinecraftServer server = ServerLifecycleHooks.getCurrentServer();
        for (UUID id : event.getParticipants()) {
            ServerPlayer player = server.getPlayerList().getPlayer(id);
            if (player != null) {
                player.getInventory().placeItemBackInInventory(new ItemStack(Items.DIAMOND, 3));
            }
        }
    }

    @SubscribeEvent
    public static void onRewards(BossFightEvent.Rewards event) {
        event.getItems().add(new ItemStack(Items.CAKE));
    }
}
```

`getParticipants()` includes players who were knocked out or left; add your own condition if only the players present
at the end should get something.

Starting a fight with invitations:

```java
public static void inviteParty(ServerPlayer leader, List<ServerPlayer> party) {
    List<UUID> ids = party.stream().map(ServerPlayer::getUUID).toList();
    StartResult result = FestiveSkiesApi.startFight("snowman", FightOptions.invitation(60, ids));
    if (!result.started()) {
        leader.sendSystemMessage(Component.literal("No fight: " + result));
    }
}
```

Validating a site and starting a fight there on real health:

```java
public static SiteResult fightHere(ServerPlayer player) {
    String boss = "midnight_clock";
    int radius = FestiveSkiesApi.requirements(boss).orElseThrow().radius();
    ServerLevel level = player.serverLevel();
    BlockPos floor = player.blockPosition().below();
    BossSite site = BossSite.of(level, floor, radius);
    SiteResult check = FestiveSkiesApi.validateSite(boss, site);
    if (!check.ok()) {
        return check;
    }
    FightOptions options = FightOptions.open(30).withDamageMode(DamageMode.REAL);
    return FestiveSkiesApi.startFightAt(boss, site, options);
}
```

The snowman at a site with braziers of your choice:

```java
List<BlockPos> braziers = List.of(centre.offset(10, 0, 0), centre.offset(-10, 0, 0),
        centre.offset(0, 0, 10), centre.offset(0, 0, -10));
SiteResult result = FestiveSkiesApi.startFightAt("snowman", BossSite.of(level, centre, 24, braziers),
        new FightOptions(45, false, Set.of()));
```

Refusing the holiday fights, and overriding the finale text:

```java
NeoForge.EVENT_BUS.addListener(BossFightEvent.Announce.class, event -> {
    if (event.getOrigin() == FightOrigin.HOLIDAY) {
        event.setCanceled(true);
    }
});
NeoForge.EVENT_BUS.addListener(FinaleTextEvent.class, event -> event.setText("HELLO {year}"));
```

Imports for the last three snippets come from `io.github.thefricadelle.festiveskies.api` (`BossFightEvent`,
`BossSite`, `DamageMode`, `FestiveSkiesApi`, `FightOptions`, `FightOrigin`, `FinaleTextEvent`, `SiteResult`,
`StartResult`), `net.minecraft` (`BlockPos`, `Component`, `ServerLevel`, `ServerPlayer`), `java.util` and
`net.neoforged.neoforge.common.NeoForge`.

### 11. What is not in the API

- No registration of new bosses, arenas or holidays.
- No spawning of a boss outside a fight, and no fight outside the After Party dimension other than at a validated site.
- No control of a running fight beyond `stopFight`: no damage to the boss, no phase skipping, no moving the circle.
- No client side API: the visual and sound effects, the HUD and the client settings are not exposed.
- No access to the sleigh, the gifts, the holiday calendar or the other features of the mod. Datapacks change the
  loot tables (`data/festiveskies/loot_table/...`); `/festive afterparty start <event> [seconds]` and `/festive
  afterparty stop` drive the same fight engine from commands, functions and command blocks.

### 12. Versioning

Everything on this page was introduced in Festive Skies 1.1.0: the `api` package, `FestiveSkiesApi`, every record,
enum and event listed here, the site fights and the damage modes. A later version will say here what it adds. Declare
`versionRange = "[1.1.0,)"`.

### 13. Licence

Festive Skies is not open source: all rights are reserved by THEFricadelle. The full licence text is public at
<https://github.com/THEFricadelle/mc-mods-issues/tree/main/licenses/festive-skies>; it is the only reference. On
using the API, section 3(d) of the licence (version 3.1) says, word for word:

> (d) create, distribute, or publish derivative works, forks, or modified
> versions of the Mod or its source. Compiling another mod against the
> unmodified Official Build without redistributing it, and calling the
> Mod's public package io.github.thefricadelle.festiveskies.api from that
> mod, is permitted and does not by itself make that mod a derivative
> work; it grants no right to bundle, re-upload, or modify the Mod.
> Code samples published by the Author in the Mod's official API
> documentation may be copied and adapted in such a mod;

In short: you may compile your mod against the official jar, call the `api` package and copy the examples of this
page into your mod; you may not bundle, re-upload
or modify the jar, and the permission does not cover the internal classes. Anything else needs the author's written
permission, through the licence page above.

### 14. Questions

- Support and bug reports: <https://github.com/THEFricadelle/mc-mods-issues/issues>
- Discord: <https://discord.gg/ydS6vy6Vtn>

## Français

### 1. À quoi sert l'API

Festive Skies organise des combats de boss de l'After Party une fois l'événement principal d'une fête terminé. L'API
publique permet à un autre mod ou à un modpack de lancer ces combats à la demande, à n'importe quelle date, et de les
suivre :

- lister les boss ;
- lancer un combat dans la dimension After Party du mod (salle d'attente, arène, cœurs de combat, récompenses), ouvert
  à tous ou sur invitation ;
- lancer un combat sur un site de votre propre monde (une clairière circulaire plate trouvée ou construite), en cœurs
  de combat ou en vraie vie ;
- arrêter un combat et lire le combat en cours ;
- écouter les événements de chaque combat (annonce, début, phase, récompenses, fin) ;
- changer le texte que le final du feu d'artifice du Nouvel An écrit dans le ciel.

**Promesse de stabilité.** L'API, c'est le paquet `io.github.thefricadelle.festiveskies.api` et rien d'autre. Ses types
publics, méthodes, composants de records, constantes d'énumération et événements restent valables sur les versions
1.x du mod ; des constantes ou des méthodes peuvent s'ajouter. Toutes les autres classes du jar sont internes : elles
peuvent changer ou disparaître à n'importe quelle version, et ne sont couvertes ni par cette page ni par la permission
de la licence de la section 13.

Comme de nouvelles constantes peuvent apparaître dans une version ultérieure, un `switch` sur `StartResult`,
`SiteResult`, `FightOrigin`, `FightOutcome`, `FightState` ou `DamageMode` doit garder une branche `default`.

### 2. Prérequis et mise en place

- Minecraft 1.21.1, NeoForge 21.1.250 ou plus récent, Java 21.
- Festive Skies 1.1.0 ou plus récent, mod id `festiveskies`. Il a besoin de GeckoLib (4.9 ou plus) à l'exécution.
- Il n'y a pas d'artefact Maven. Téléchargez le jar officiel depuis la page du mod, placez-le dans votre projet (par
  exemple `libs/festiveskies-1.1.0.jar`) et compilez contre lui comme fichier local. Ne l'intégrez jamais dans votre
  jar, ne le remettez jamais en ligne, ne le publiez jamais dans un dépôt : les joueurs installent Festive Skies
  eux-mêmes.

`build.gradle` (ModDevGradle) :

```groovy
dependencies {
    compileOnly files("libs/festiveskies-1.1.0.jar")
    // Seulement pour lancer Festive Skies dans votre client ou serveur de dev :
    // localRuntime files("libs/festiveskies-1.1.0.jar")
    // localRuntime "software.bernie.geckolib:geckolib-neoforge-1.21.1:<une version 4.9+>"
}
```

`localRuntime` est la configuration du MDK NeoForge 1.21.1 (`runtimeClasspath.extendsFrom localRuntime`) ; si votre
build n'en a pas, mettez les deux jars dans le dossier `mods` de votre dossier de lancement.

`src/main/resources/META-INF/neoforge.mods.toml`, en remplaçant `examplemod` par votre mod id :

```toml
[[dependencies.examplemod]]
modId = "festiveskies"
type = "optional"        # ou "required" si votre mod ne peut pas s'en passer
versionRange = "[1.1.0,)"
ordering = "NONE"
side = "BOTH"
```

Avec une dépendance optionnelle, n'appelez l'API que si `ModList.get().isLoaded("festiveskies")` est vrai, et gardez
toute référence aux types de l'API dans des classes chargées seulement dans ce cas.

### 3. Fils d'exécution et côté

- Tout se passe sur le serveur logique. Le client d'un joueur voit les combats mais n'expose rien.
- `FestiveSkiesApi.bosses()` et `FestiveSkiesApi.requirements(String)` peuvent être appelées depuis n'importe quel fil
  une fois les mods chargés.
- `startFight`, `stopFight` et `currentFight` doivent être appelées sur le fil du serveur (un tick serveur, une
  commande, un écouteur d'événement serveur) pendant qu'un serveur tourne. Ailleurs, ou sans serveur, elles lèvent
  `IllegalStateException`.
- `validateSite` et `startFightAt` ne lèvent jamais d'exception pour cette raison : hors du fil du serveur, ou sans
  serveur, elles répondent `SiteResult.WRONG_THREAD`.
- Les refus sont des codes de résultat, pas des exceptions : `StartResult` pour `startFight`, `SiteResult` pour les
  méthodes de site.
- Les seules autres exceptions viennent des constructeurs des records : `FightOptions` lève
  `IllegalArgumentException` quand `leadSeconds` sort de 0 à 3600 (`FightOptions.MAX_LEAD_SECONDS`) et
  `NullPointerException` pour un mode de dégâts nul ; `BossSite` lève `NullPointerException` pour une dimension ou un
  centre nul et `IllegalArgumentException` pour un rayon négatif.
- Tous les événements de l'API sont publiés sur `NeoForge.EVENT_BUS` (le bus du jeu), sur le fil du serveur.
- Un seul combat à la fois sur tout le serveur, dans la dimension ou sur un site.

### 4. Lister les boss

```java
public static List<BossInfo> bosses()
public record BossInfo(String id, String eventId, Component name)
```

`id` est la valeur que prennent toutes les autres méthodes ; `eventId` est la fête à laquelle le boss appartient ;
`name` est son nom affiché traduit. En 1.1.0 la liste contient :

| `id` | `eventId` | Boss |
|---|---|---|
| `snowman` | `christmas` | le boss de Noël |
| `midnight_clock` | `new_years_eve` | le boss de la Saint-Sylvestre |

Lisez la liste plutôt que de l'écrire en dur : un boss n'y figure que tant que sa fête fait partie du mod.

### 5. Lancer, arrêter et lire un combat

```java
public static StartResult startFight(String bossId, int leadSeconds)
public static StartResult startFight(String bossId, FightOptions options)
public static boolean stopFight()
public static Optional<FightSnapshot> currentFight()
```

`startFight` annonce un combat dans la dimension After Party. Il commence après le délai, quelle que soit la date et
que la fête du boss soit active ou non. Pendant le délai, les joueurs rejoignent avec `/festive afterparty join` (ou le
lien dans le chat) et attendent dans la salle d'attente ; puis ils affrontent le boss dans son arène avec les mêmes
cœurs de combat et récompenses qu'un combat de fête. Les récompenses comptent dans le réglage serveur
`afterParty.rewardsPerPlayer` (1 par défaut) pour la fête du boss et l'année en cours, comme pour tout autre combat.
`startFight(bossId, leadSeconds)` équivaut à `startFight(bossId, FightOptions.open(leadSeconds))`.

`stopFight()` termine le combat en cours tout de suite, à n'importe quelle étape, renvoie ses joueurs chez eux et
déclenche `Ended` avec `FightOutcome.CANCELLED`. Elle répond `false` quand il n'y avait pas de combat.

`currentFight()` renvoie une image prise au moment de l'appel ; elle ne suit pas le combat ensuite.

#### FightOptions

```java
public record FightOptions(int leadSeconds, boolean broadcast, Set<UUID> invited, DamageMode damageMode)
public FightOptions(int leadSeconds, boolean broadcast, Set<UUID> invited)   // DamageMode.COMBAT_HEARTS
public FightOptions withDamageMode(DamageMode mode)
public static FightOptions open(int leadSeconds)                              // annoncé à tous, ouvert à tous
public static FightOptions invitation(int leadSeconds, Collection<UUID> players)  // non annoncé, eux seuls
public static final int MAX_LEAD_SECONDS = 3600;
```

| Composant | Sens |
|---|---|
| `leadSeconds` | secondes entre l'annonce et le début, de 0 à 3600 |
| `broadcast` | `true` : l'annonce, les rappels et le lien pour rejoindre vont à tous les joueurs du serveur ; `false` : seulement aux invités et aux combattants. Ignoré sur un site |
| `invited` | les joueurs autorisés à rejoindre ; vide veut dire tout le monde |
| `damageMode` | `COMBAT_HEARTS` (par défaut) ou `REAL`, voir la section 7 |

#### StartResult

| Constante | Sens |
|---|---|
| `STARTED` | le combat est annoncé ; il commence à la fin du délai |
| `UNKNOWN_BOSS` | aucun boss n'a cet id |
| `DISABLED` | l'After Party est désactivée (`afterParty.enabled`) |
| `NO_DIMENSION` | la dimension After Party manque (son datapack est désactivé) |
| `BUSY` | un autre combat est en cours |
| `CANCELLED` | un écouteur de `BossFightEvent.Announce` a refusé le combat |

Les vérifications se font dans l'ordre de ce tableau, qui n'est pas l'ordre de déclaration des constantes de l'enum.
`started()` n'est vrai que pour `STARTED`.

#### FightSnapshot

```java
public record FightSnapshot(long fightId, String bossId, FightOrigin origin, FightState state,
                            int secondsBeforeStart, Set<UUID> fighters, float bossHealth, int phase,
                            ResourceKey<Level> dimension, BlockPos centre, int radius, boolean atSite,
                            DamageMode damageMode)
```

| Composant | Sens |
|---|---|
| `fightId` | numéro du combat, unique dans ce monde (le même que `getFightId()` des événements) |
| `bossId`, `origin` | le boss et qui a demandé le combat |
| `state` | `PREPARING` (délai), `LAUNCHING` (délai écoulé, combattants en route vers l'arène), `RUNNING` (le boss est là), `ENDING` (le boss est vaincu, les gagnants restent un moment) |
| `secondsBeforeStart` | secondes restantes pendant `PREPARING`, sinon 0 |
| `fighters` | les combattants actuels, y compris les déconnectés dont la place est gardée |
| `bossHealth` | vie restante dans la barre actuelle du boss, de 0 à 1 (1 avant son apparition, 0 une fois vaincu) |
| `phase` | la phase ou la barre actuelle du boss, 0 pour la première |
| `dimension`, `centre`, `radius` | où est le cercle du combat : le bloc de sol sous son milieu et son rayon en blocs |
| `atSite` | `true` pour un combat lancé avec `startFightAt` |
| `damageMode` | comment les combattants sont blessés |

Un combat sur site n'a ni salle d'attente ni dôme : il passe directement de `PREPARING` à `RUNNING`.

#### FightOrigin

`HOLIDAY` (la fête elle-même), `EXTRA_TIME` (un horaire réglé dans `afterParty.extraTimes`), `COMMAND` (`/festive
afterparty start`, aussi depuis les datapacks, fonctions et blocs de commande), `ADMIN_MENU`, `RESPAWN` (le combat
revient après une victoire ou une défaite, `afterParty.respawnAfter*`), `API` (tout appel de `FestiveSkiesApi`).

### 6. Combats sur un site personnalisé

```java
public static Optional<BossRequirements> requirements(String bossId)
public static SiteResult validateSite(String bossId, BossSite site)
public static SiteResult startFightAt(String bossId, BossSite site, FightOptions options)
```

Un site est un lieu hors de la dimension After Party où l'on affronte le boss : une clairière circulaire plate.
Vérifiez-le avec `validateSite` (rien n'est lancé), puis lancez le combat avec `startFightAt`, qui le valide à nouveau.

#### BossSite

```java
public record BossSite(ResourceKey<Level> dimension, BlockPos centreFloor, int radius, List<BlockPos> braziers)
public static BossSite of(ServerLevel level, BlockPos centreFloor, int radius)
public static BossSite of(ServerLevel level, BlockPos centreFloor, int radius, List<BlockPos> braziers)
```

- `centreFloor` : le bloc de sol sous le milieu du cercle ; les joueurs se tiennent dessus.
- `radius` : le rayon du cercle libre que vous offrez. Il doit atteindre le rayon du boss ; une valeur plus grande est
  acceptée, et le combat utilise toujours le rayon du boss autour du centre.
- `braziers` : les blocs de sol sous les braseros (bonhomme de neige seulement), ou vide.

#### BossRequirements

```java
public record BossRequirements(String bossId, int radius, int headroom, int braziers, List<Vec3> props,
                               int unevenPercent)
```

Valeurs en 1.1.0 :

| Boss | `radius` | `headroom` | `braziers` | `props` | `unevenPercent` |
|---|---|---|---|---|---|
| `snowman` | 24 | 16 | 4 | 4 points (ses braseros par défaut) | 2 |
| `midnight_clock` | 24 | 16 | 0 | 3 points (ses clés à remonter) | 2 |

`props` sont des décalages depuis le point posé sur le bloc de sol du centre, là où le boss place ses accessoires
fixes ; laissez-les dégagés si vous décorez le site. Lisez les valeurs avec `requirements` plutôt que de recopier ce
tableau.

#### Ce qu'est un site valide

- **Sol.** Chaque colonne du cercle (chaque bloc dont la distance horizontale au centre ne dépasse pas le rayon du
  boss) a un dessus solide à la hauteur de `centreFloor` : un bloc avec une boîte de collision d'au moins trois quarts
  de bloc de haut et sans fluide. Une colonne peut aussi être décalée d'un bloc : un creux (le dessus solide un bloc
  plus bas, rien de gênant à la hauteur du centre) ou une marche (un bloc solide posé sur le sol). Au plus
  `unevenPercent` pour cent (2 %) des colonnes peuvent être décalées.
- **Hauteur libre.** Au-dessus du sol, `headroom` (16) blocs sont libres dans chaque colonne du cercle. Un bloc gêne
  quand il contient un fluide ou a une boîte de collision de plus d'un quart de bloc : herbe, fleurs, tapis et fines
  couches de neige passent, un arbre, un mur ou une dalle non. Le bloc de sol et les 16 blocs au-dessus doivent tenir
  dans la hauteur de construction du niveau.
- **Chunks.** Chaque chunk du carré de rayon du boss plus 4 blocs autour du centre, arrondi aux chunks entiers, est
  chargé (la marge hors du cercle est l'endroit où l'on dépose les joueurs).
- **Braseros** (bonhomme de neige seulement). Soit aucune position, et le bonhomme place ses quatre braseros aux quatre
  points cardinaux, soit exactement 4 positions distinctes. Chacune est à au moins 4 blocs du centre et au plus 22
  blocs (2 blocs en deçà du bord du cercle de 24), à la même hauteur que `centreFloor`, sur un bloc solide sans rien
  posé dessus. Pour l'horloge, ne donnez aucune position : toute liste donnée à un boss sans braseros échoue avec
  `BRAZIER_COUNT`.

#### SiteResult, dans l'ordre des vérifications

| Constante | Renvoyée quand |
|---|---|
| `VALID` | `validateSite` : le site convient au boss |
| `STARTED` | `startFightAt` : le combat est annoncé sur le site |
| `WRONG_THREAD` | pas sur le fil du serveur, ou aucun serveur ne tourne |
| `UNKNOWN_BOSS` | aucun boss n'a cet id |
| `BUSY` | un autre combat est en cours |
| `DISABLED` | l'After Party est désactivée (`afterParty.enabled`) |
| `LEVEL_NOT_LOADED` | le niveau du site n'est pas chargé sur ce serveur |
| `RESERVED_DIMENSION` | le site est dans la dimension After Party : utilisez `startFight` |
| `TOO_SMALL` | `site.radius()` est inférieur au rayon du boss |
| `CHUNKS_NOT_LOADED` | un chunk du carré de rayon plus 4 blocs autour du centre (chunks entiers) n'est pas chargé |
| `NO_HEADROOM` | un bloc occupe la hauteur libre, ou celle-ci dépasse le haut (ou le sol le bas) du niveau |
| `FLOOR_NOT_SOLID` | une colonne n'a pas de sol solide à la hauteur du centre ni un bloc plus bas (un trou, un fluide) |
| `FLOOR_UNEVEN` | plus de `unevenPercent` pour cent des colonnes sont décalées d'un bloc |
| `BRAZIER_COUNT` | des positions sont données, mais pas exactement `braziers()`, ou deux fois la même |
| `BRAZIER_OUTSIDE` | un brasero est à moins de 4 blocs du centre ou à moins de 2 blocs du bord |
| `BRAZIER_NOT_ON_FLOOR` | un brasero n'est pas à la hauteur du sol du centre, pas sur un bloc solide, ou a un bloc dessus |
| `CANCELLED` | `startFightAt` seulement : un écouteur de `BossFightEvent.Announce` a refusé le combat |

`ok()` est vrai pour `VALID` et `STARTED`. `validateSite` fait toutes les vérifications de `startFightAt` qui
précèdent l'événement `Announce`, dans le même ordre : un site validé se lancerait aussitôt, toutes choses égales par
ailleurs. Le parcours du sol teste sol et hauteur libre colonne par colonne, donc `NO_HEADROOM` et `FLOOR_NOT_SOLID`
viennent dans l'ordre de la première colonne fautive. `validateSite` ne peut pas promettre le lancement : un combat peut
commencer, la config ou les blocs et chunks du site peuvent changer entre les deux appels, et un écouteur d'`Announce`
peut encore refuser le lancement (`CANCELLED`).

#### Qui devient combattant

- Pendant le délai, les joueurs proches du cercle (dans le niveau du site, à environ deux fois le rayon, et autorisés
  par `invited`) voient le compte à rebours et le bord du cercle. `options.broadcast()` est ignoré ; personne n'est
  téléporté.
- À la fin du délai, chaque joueur dans le cercle devient combattant là où il se tient : dans le rayon, de juste sous le
  sol jusqu'au plafond de confinement, vivant, pas spectateur, pas endormi, dans `invited` quand la liste n'est pas
  vide, jusqu'à `afterParty.maxPlayers` (20 par défaut). Avec moins de `afterParty.minPlayers` (1 par défaut), le
  combat est annulé.
- Pendant que le boss est là, un joueur autorisé qui entre dans le cercle rejoint si `afterParty.lateEntry` est actif
  (par défaut). Un joueur mis hors combat, ou mort en mode `REAL`, ne peut plus entrer.
- Un combattant qui se déconnecte ou change de dimension est hors du combat. Avec `afterParty.containment` actif (par
  défaut), les combattants sont retenus dans le cercle ; sans, un combattant à plus de 8 blocs au-delà du bord est hors
  du combat.
- Les joueurs hors du combat (plus de cœurs de combat, départ, fin) sont déposés juste à l'extérieur du cercle.

#### Garanties sur un site

- Aucun bloc n'est posé, cassé ou modifié. Les plaques de glace et les marques au sol sont dessinées par les clients ;
  le boss et ses accessoires sont des entités, retirées quelle que soit la fin du combat, et jamais sauvegardées avec
  le monde.
- Aucun chunk n'est jamais chargé de force.
- Le combat est annulé (`FightOutcome.CANCELLED`) quand les chunks du cercle ne tournent pas à la fin du délai, ou
  cessent de tourner deux vérifications de suite pendant que le boss est là (une vérification par seconde), ou quand
  aucun combattant n'est dans le cercle pendant cinq secondes alors que le boss est là.
- Un combat sur site ne revient jamais de lui-même : `afterParty.respawnAfter*` ne vaut que pour l'arène.

### 7. Modes de dégâts

`FightOptions.damageMode()` s'applique à tout combat lancé par l'API, dans l'arène ou sur un site. Les combats de fête,
de commande et du menu admin utilisent toujours `COMBAT_HEARTS`.

- `COMBAT_HEARTS` (par défaut) : les règles de l'arène. Chaque blessure va dans une barre séparée de cœurs de combat,
  la vraie vie reste pleine, personne ne meurt ni ne perd quoi que ce soit (objets, durabilité, expérience). Un
  combattant à zéro est hors du combat. Les boss ont été réglés pour ce mode.
- `REAL` : la vie vanilla. Les coups du boss et tout le reste font de vrais dégâts, un combattant peut mourir et lâche
  ce que les règles du monde prévoient, armures et outils s'usent. Un combattant qui meurt est hors du combat et ne
  peut plus y entrer. Les boss frappent aussi fort qu'en cœurs de combat : prévoyez l'équipement, ou l'enjeu, en
  conséquence.

### 8. Événements

Tous les événements sont publiés sur `NeoForge.EVENT_BUS`, sur le fil du serveur, pour chaque combat quelle que soit
son origine. Écoutez les classes imbriquées concrètes ; les bases abstraites `BossFightEvent` et
`BossFightEvent.OfFight` ne peuvent pas être écoutées. Un écouteur qui lève une exception est journalisé et ne casse
pas le combat, mais les autres écouteurs de cet événement peuvent alors être sautés. Ne lancez ni n'arrêtez jamais un
combat depuis un écouteur d'`Announce`.

Chaque `BossFightEvent` a `getBossId()` et `getOrigin()` ; tous sauf `Announce` ont aussi `getFightId()`.

| Événement | Quand | Données en plus | Annulable ou modifiable |
|---|---|---|---|
| `BossFightEvent.Announce` | un combat va être annoncé, après les vérifications du mod (activé, dimension, pas d'autre combat ; pour un site, toute la validation) | `getLeadSeconds()` | annulable (`setCanceled(true)`) : l'appelant reçoit `CANCELLED` et rien n'est envoyé aux joueurs |
| `BossFightEvent.Started` | le boss vient d'apparaître, dans son arène ou sur le site | `getFighters()` (`Set<UUID>`) | non |
| `BossFightEvent.PhaseChanged` | le boss passe d'une phase ou d'une barre de vie à la suivante | `getPreviousPhase()`, `getPhase()` (0 pour la première) | non |
| `BossFightEvent.Rewards` | après une victoire, une fois par gagnant qui va recevoir les récompenses du boss (tirées de sa loot table, après la vérification de la limite par joueur) | `getPlayer()` (`ServerPlayer`), `getItems()` | la liste est modifiable : ajoutez, retirez ou remplacez des piles ; ce qui reste est donné |
| `BossFightEvent.Ended` | le combat est fini et retiré ; ses joueurs sont déjà rentrés (arène) ou déposés à côté du cercle (site) | `getOutcome()`, `getParticipants()` (chaque joueur qui l'a rejoint, mis hors combat et partis compris) | non |
| `FinaleTextEvent` | voir la section 9 | `getYear()`, `getText()` | `setText(String)` |

`FightOutcome` : `VICTORY` (le boss est vaincu ; `Ended` arrive quand les gagnants partent, après `Rewards`), `DEFEAT`
(plus aucun combattant alors que le boss tenait debout : dans l'arène, tous ont été mis hors combat ou sont partis ;
sur un site, tous sont partis et au moins un a été mis hors combat), `CANCELLED` (arrêt par une commande ou l'API, trop
peu de joueurs au début, arrêt du serveur, erreur dans le combat ; sur un site aussi, tous partis sans mise hors
combat, personne dans le cercle pendant cinq secondes, ou ses chunks ne tournent plus).

Ordre dans un combat normal : `Announce`, puis après le délai `Started`, puis `PhaseChanged` à chaque nouvelle phase,
puis en cas de victoire un `Rewards` par gagnant, puis `Ended`. Un `Announce` annulé ne déclenche rien d'autre. Un
combat arrêté ou annulé avant l'apparition du boss déclenche `Announce` puis `Ended` avec `CANCELLED`, sans `Started`.
`Ended` est déclenché exactement une fois pour chaque combat annoncé.

### 9. Le texte du final du Nouvel An

```java
public final class FinaleTextEvent extends Event {
    public int getYear()
    public String getText()
    public void setText(String text)
}
```

Publié quand le final du feu d'artifice du Nouvel An est planifié, et quand un opérateur prévisualise la fusée texte
avec `/festive fireworks year`. `getYear()` est l'année qui commence. `getText()` part du réglage serveur
`newYear.finaleText` (`{year}` par défaut, 64 caractères au plus dans la config) avec `{year}` déjà remplacé. `setText`
prend n'importe quel texte non nul, qui peut de nouveau contenir `{year}`. Le résultat est ensuite dessiné avec la
police à points du mod :

- lettres en majuscules, accents retirés ;
- seulement les majuscules A à Z, les chiffres, l'espace, `! ? . - + ' & :` et un cœur ; les autres caractères sont
  ignorés ;
- 12 caractères au plus, espaces compris, coupé à un mot quand c'est possible ;
- jusqu'à 6 caractères sur une ligne, au-delà deux lignes coupées à l'espace le plus proche du milieu ;
- l'année quand il ne reste rien.

### 10. Exemples

Une récompense en cas de victoire, et une pile en plus dans les récompenses du boss :

```java
import io.github.thefricadelle.festiveskies.api.BossFightEvent;
import io.github.thefricadelle.festiveskies.api.FightOutcome;
import java.util.UUID;
import net.minecraft.server.MinecraftServer;
import net.minecraft.server.level.ServerPlayer;
import net.minecraft.world.item.ItemStack;
import net.minecraft.world.item.Items;
import net.neoforged.bus.api.SubscribeEvent;
import net.neoforged.fml.common.EventBusSubscriber;
import net.neoforged.neoforge.server.ServerLifecycleHooks;

@EventBusSubscriber(modid = "examplemod")
public final class BossRewards {
    @SubscribeEvent
    public static void onEnded(BossFightEvent.Ended event) {
        if (event.getOutcome() != FightOutcome.VICTORY) {
            return;
        }
        MinecraftServer server = ServerLifecycleHooks.getCurrentServer();
        for (UUID id : event.getParticipants()) {
            ServerPlayer player = server.getPlayerList().getPlayer(id);
            if (player != null) {
                player.getInventory().placeItemBackInInventory(new ItemStack(Items.DIAMOND, 3));
            }
        }
    }

    @SubscribeEvent
    public static void onRewards(BossFightEvent.Rewards event) {
        event.getItems().add(new ItemStack(Items.CAKE));
    }
}
```

`getParticipants()` inclut les joueurs mis hors combat ou partis ; ajoutez vos propres conditions si seuls les joueurs
présents à la fin doivent recevoir quelque chose.

Lancer un combat sur invitation :

```java
public static void inviteParty(ServerPlayer leader, List<ServerPlayer> party) {
    List<UUID> ids = party.stream().map(ServerPlayer::getUUID).toList();
    StartResult result = FestiveSkiesApi.startFight("snowman", FightOptions.invitation(60, ids));
    if (!result.started()) {
        leader.sendSystemMessage(Component.literal("No fight: " + result));
    }
}
```

Valider un site et y lancer un combat en vraie vie :

```java
public static SiteResult fightHere(ServerPlayer player) {
    String boss = "midnight_clock";
    int radius = FestiveSkiesApi.requirements(boss).orElseThrow().radius();
    ServerLevel level = player.serverLevel();
    BlockPos floor = player.blockPosition().below();
    BossSite site = BossSite.of(level, floor, radius);
    SiteResult check = FestiveSkiesApi.validateSite(boss, site);
    if (!check.ok()) {
        return check;
    }
    FightOptions options = FightOptions.open(30).withDamageMode(DamageMode.REAL);
    return FestiveSkiesApi.startFightAt(boss, site, options);
}
```

Le bonhomme de neige sur un site, avec des braseros de votre choix :

```java
List<BlockPos> braziers = List.of(centre.offset(10, 0, 0), centre.offset(-10, 0, 0),
        centre.offset(0, 0, 10), centre.offset(0, 0, -10));
SiteResult result = FestiveSkiesApi.startFightAt("snowman", BossSite.of(level, centre, 24, braziers),
        new FightOptions(45, false, Set.of()));
```

Refuser les combats de fête, et remplacer le texte du final :

```java
NeoForge.EVENT_BUS.addListener(BossFightEvent.Announce.class, event -> {
    if (event.getOrigin() == FightOrigin.HOLIDAY) {
        event.setCanceled(true);
    }
});
NeoForge.EVENT_BUS.addListener(FinaleTextEvent.class, event -> event.setText("HELLO {year}"));
```

Les imports des trois derniers extraits viennent de `io.github.thefricadelle.festiveskies.api` (`BossFightEvent`,
`BossSite`, `DamageMode`, `FestiveSkiesApi`, `FightOptions`, `FightOrigin`, `FinaleTextEvent`, `SiteResult`,
`StartResult`), de `net.minecraft` (`BlockPos`, `Component`, `ServerLevel`, `ServerPlayer`), de `java.util` et de
`net.neoforged.neoforge.common.NeoForge`.

### 11. Ce qui n'est pas dans l'API

- Pas d'enregistrement de nouveaux boss, arènes ou fêtes.
- Pas d'apparition d'un boss hors d'un combat, et pas de combat hors de la dimension After Party sinon sur un site
  validé.
- Pas de contrôle d'un combat en cours au-delà de `stopFight` : pas de dégâts au boss, pas de saut de phase, pas de
  déplacement du cercle.
- Pas d'API côté client : les effets visuels et sonores, le HUD et les réglages client ne sont pas exposés.
- Pas d'accès au traîneau, aux cadeaux, au calendrier des fêtes ni aux autres fonctionnalités du mod. Les datapacks
  changent les loot tables (`data/festiveskies/loot_table/...`) ; `/festive afterparty start <event> [seconds]` et
  `/festive afterparty stop` pilotent le même moteur de combat depuis les commandes, fonctions et blocs de commande.

### 12. Versions

Tout ce qui figure sur cette page est apparu dans Festive Skies 1.1.0 : le paquet `api`, `FestiveSkiesApi`, chaque
record, énumération et événement cités ici, les combats sur site et les modes de dégâts. Une version ultérieure
indiquera ici ce qu'elle ajoute. Déclarez `versionRange = "[1.1.0,)"`.

### 13. Licence

Festive Skies n'est pas open source : tous droits réservés par THEFricadelle. Le texte complet de la licence est public
sur <https://github.com/THEFricadelle/mc-mods-issues/tree/main/licenses/festive-skies> ; c'est la seule référence. Sur
l'usage de l'API, la section 3(d) de la licence (version 3.1) dit, mot pour mot (texte original en anglais) :

> (d) create, distribute, or publish derivative works, forks, or modified
> versions of the Mod or its source. Compiling another mod against the
> unmodified Official Build without redistributing it, and calling the
> Mod's public package io.github.thefricadelle.festiveskies.api from that
> mod, is permitted and does not by itself make that mod a derivative
> work; it grants no right to bundle, re-upload, or modify the Mod.
> Code samples published by the Author in the Mod's official API
> documentation may be copied and adapted in such a mod;

En bref : vous pouvez compiler votre mod contre le jar officiel, appeler le paquet `api` et copier les exemples de
cette page dans votre mod ; vous ne pouvez pas
intégrer, remettre en ligne ou modifier le jar, et la permission ne couvre pas les classes internes. Tout le reste
demande la permission écrite de l'auteur, par la page de la licence ci-dessus.

### 14. Questions

- Support et signalement de bugs : <https://github.com/THEFricadelle/mc-mods-issues/issues>
- Discord : <https://discord.gg/ydS6vy6Vtn>
