# Street Fighter III 3rd Strike (sfiii3nr1) cheat patches

Each entry is a C source diff in `patches/` and BPS patches for the program chips in
`~/Downloads/sf3_ggpatch/<slug>/`. See `../AGENTS.md` for how they are written, built and applied.
Entries are in **Recorded:** order, newest last.

## Normal hits do double damage

**Source diff:** `patches/normal-hits-do-double-damage.diff`
**BPS:** `sf3_ggpatch/normal-hits-do-double-damage/` (simm1.0-.3)
**Changes:** 36 bytes. 06700000-0670001F: the new `cal_damage_vitality` (32 bytes of code and literal
pool). 0608D875, 0608EF91, 0608F381: the address of `cal_damage_vitality` in the literal pools of
`set_damage_and_piyo`, `player_at_vs_effect_dm` and `effect_at_vs_effect_dm` (3 bytes each).
**Recorded:** 2026-11-15 19:02:32

**Mechanism:** `cal_damage_vitality` (`src/pow_pow.c`) works out the damage of a hit:

```c
ds->wu.dm_vital = power * rate / 100;
if (as->wu.work_id == 1) {
    ds->wu.dm_vital = ds->wu.dm_vital * as->att_plus / 8;
}
if (ds->wu.work_id == 1) {
    ds->wu.dm_vital = ds->wu.dm_vital * ds->def_plus / 8;
}
```

`power` comes from `Power_Data` (the attack's power), `rate` from `Pow_Control_Data_1` (the round
level). This is a hook: the original is renamed `cal_damage_vitality_orig` and stays where it was, and a
new `cal_damage_vitality` in the CHEAT section (06700000) calls it, then doubles the result:

```c
ds->wu.dm_vital = ds->wu.dm_vital * 2;
```

The callers in other files load the function's address from their literal pools, so they now call the
new one. Nothing else moves.

**Evidence:** `cal_damage_vitality` is called from `set_damage_and_piyo` (`src/HITCHECK.c`, a
fighter's attack hitting the other fighter), `player_at_vs_effect_dm` (`src/HITPLEF.c`) and
`effect_at_vs_effect_dm` (`src/HITEFEF.c`). The last two only call it for effects with work id 122 or
123; other effects get `dm_vital = 256`. Projectiles hitting a fighter go through
`effect_at_vs_player_dm` (`src/HITEFPL.c`), which calls `cal_damage_vitality_eff` instead.
`sf3_cheat.py` found no moved code or data. `git apply --check` against main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME on 2026-11-15: it works.
- Projectiles (fireballs and other effects that hit a fighter) do normal damage. Doubling them too
  would need the same hook on `cal_damage_vitality_eff`.
- Both fighters, player or CPU, do double damage.
- `set_damage_and_piyo` scales the doubled damage again afterwards (for example x125/100 for some
  hit states), as before.
- The stun gauge (`dm_piyo`) is not changed.

## Projectiles do double damage

**Source diff:** `patches/projectiles-do-double-damage.diff`
**BPS:** `sf3_ggpatch/projectiles-do-double-damage/` (simm1.0-.3)
**Changes:** 30 bytes. 06700000-0670001F: the new `cal_damage_vitality_eff` (code and literal pool).
0608F105: the address of `cal_damage_vitality_eff` in the literal pool of `effect_at_vs_player_dm` (3 bytes).
**Recorded:** 2026-11-15 19:56:29

Tags: `demo-ready` `play-start`

**Mechanism:** This is the projectile version of "Normal hits do double damage".
`cal_damage_vitality_eff` (`src/pow_pow.c`) works out the damage when an effect (a fireball or other
projectile) hits a fighter, the same way as `cal_damage_vitality`:

```c
ds->wu.dm_vital = power * rate / 100;
```

then the attacker's and defender's power-ups. This is a hook: the original is renamed
`cal_damage_vitality_eff_orig`, and a new `cal_damage_vitality_eff` in the CHEAT section calls it, then
doubles the result:

```c
ds->wu.dm_vital = ds->wu.dm_vital * 2;
```

**Evidence:** the only caller is `effect_at_vs_player_dm` (`src/HITEFPL.c`), called from HITCHECK when an
effect's attack hits a fighter. After the call it scales `dm_vital` for the defender's state (x1.25,
x1.5 or x2), the owner's taunt power-ups, and combo scaling, as before. `sf3_cheat.py` found no moved code
or data. `git apply --check` against main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-15): works.
- Normal hits (punches, kicks and specials that hit with the fighter's own body) do normal damage.
  "Normal hits do double damage" covers those. Both diffs add a hook at the end of `src/pow_pow.c`,
  so `sf3_cheat.py build` can't apply them together (checked); a combined cheat needs one diff with
  both hooks.
- Both fighters' projectiles, player or CPU, do double damage. Chip damage on block comes from the
  same value, so it doubles too.

## Player 1 never takes damage

**Source diff:** `patches/player-1-never-takes-damage.diff`
**BPS:** `sf3_ggpatch/player-1-never-takes-damage/` (simm1.0-.3)
**Changes:** 92 bytes. 06700000-0670005B: the new `setup_catch_atthit`, `Player_damage` and
`subtract_dm_vital_aiuchi`. 065EAF89: the `Player_damage` entry of the `routine_no[1]` jump table
(`data/PLMAIN_tbl.c`). 06125A01: the address of `setup_catch_atthit` in the literal pool of
`catch_cg_type_check`. 06116F05, 06118CF1: the address of `subtract_dm_vital_aiuchi` in the literal pools
of `plcnt_move` and `plcnt_b_move` (3 bytes each).
**Recorded:** 2026-11-15 19:58:07

Tags: `demo-ready` `play-start`

**Mechanism:** The EarthBound "Enemies never hurt the party" and SMB3 "Enemies and spikes never hurt the
Player" idea. Health only goes down in `subtract_dm_vital`, `subtract_dm_vital_aiuchi` (`src/PLPDM.c`)
and `subtract_cu_vital` (`src/PLPCA.c`, throws):

```c
wk->wu.vital_new -= wk->wu.dm_vital;
```

`subtract_dm_vital` is called (by a short `bsr`) from `get_damage_reaction_data`, which
`Player_damage` calls on the first frame of a hit (`routine_no[3] == RN3_START`). Hooking
`subtract_dm_vital` itself moved code (the `bsr` became a longer call), so the hook is on
`Player_damage`, which is only reached through the jump table in `data/PLMAIN_tbl.c`. Both hooks set
the damage to 0 for side 0 (player 1) and then run the original:

```c
if (wk->wu.id == 0 && wk->wu.routine_no[3] == RN3_START) {
    wk->wu.dm_vital = 0;
}
Player_damage_orig(wk);
```

`subtract_dm_vital_aiuchi` (trades, where both fighters hit each other on the same frame, called from
`src/PLCNT2.c` and `src/plcntset_2.c`) gets the same check. Throw damage is worked out by
`setup_catch_atthit` (`src/HITCHECK.c`, called only from `catch_cg_type_check` in `src/PLPCA.c`) and taken
off later by `subtract_cu_vital`, which has short calls from its own file; so `setup_catch_atthit` is
hooked instead, and sets `dm_vital = 0` after the original when the one thrown is player 1.

**Evidence:** `grep` finds `vital_new -=` for fighters only in these three functions. `Player_damage` runs
for hits and for blocked hits (chip damage). `get_damage_reaction_data` already sets `dm_vital = 0` for
`atemi_flag == 2`. `sf3_cheat.py` found no moved code or data. `git apply --check` against main:
applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-15): works.
- Player 1 still reacts to hits (hit stun, knockdown) and the stun gauge still fills, so player 1 can
  be dizzied. Only the health bar stays full.
- Player 2 gets no score for hitting player 1, since `Additinal_Score_DM` only runs when `dm_vital` is not 0.
- Player 2 takes damage as normal.

## Health drains slowly during a round

**Source diff:** `patches/health-drains-slowly.diff`
**BPS:** `sf3_ggpatch/health-drains-slowly/` (simm1.0-.3)
**Changes:** 159 bytes. 06700000-0670009F: the new `vital_cont_main`. 06095C21: its address in the literal
pool of `Game2_1` (`sf3_cheat.py` names the nearest symbol, `Game2_3`).
**Recorded:** 2026-11-15 19:59:03

Tags: `demo-ready` `curated` `play-start`

**Mechanism:** The 3rd Strike version of the OoT "Link loses a quarter heart every 20 seconds" drain (and
the Metroid, Zelda 1 and ALTTP drains). `vital_cont_main` (`src/VITAL.c`) runs once per fight frame
from `Game2_1` and redraws the health bars from `plw[pl].wu.vital_new`. This is a hook: the original is
renamed `vital_cont_main_orig`, and the new one first takes 1 point from each fighter every 30 frames:

```c
if (Allow_a_battle_f && Bonus_Game_Flag == 0 && !EXE_flag && !Game_pause && (Game_timer % 30) == 0) {
    for (i = 0; i < 2; i++) {
        if (plw[i].dead_flag == 0 && plw[i].wu.vital_new > 1 && plw[i].wu.vital_new <= VITAL_FULL) {
            plw[i].wu.vital_new--;
        }
    }
}
vital_cont_main_orig();
```

`Allow_a_battle_f` is the flag `Time_Control` uses to run the round clock, so the drain stops before
"Fight!" and after the round ends. `EXE_flag` stops it in the KO slow motion.

**Evidence:** `Game_timer` (u16) counts fight frames in `Game2_1`. A full bar is 160 points
(`VITAL_FULL`), so a full bar drains in 80 seconds; a round lasts 99 counts of 60 frames on the default
timer speed. `sf3_cheat.py` found no moved code or data. `git apply --check` against main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-15): works.
- The drain stops at 1 point, so it never KOs; the next hit does.
- Both fighters drain the same, so on time over the one who took less damage still wins.
- The red "recent damage" part of the bar should follow the drain, as it does for chip damage.

## Player 2 automatically parries every attack

**Source diff:** `patches/player-2-parries-every-attack.diff`
**BPS:** `sf3_ggpatch/player-2-parries-every-attack/` (simm1.0-.3)
**Changes:** 178 bytes. 06700000-06700093: the new `hit_check_main_process`. 30 bytes outside: its address in
10 literal pools (`Game2_1`, `Loop_Demo`, `Game08`, the bonus stages in `end_sub_*.c` and the
`debug_play*_move` routines).
**Recorded:** 2026-11-15 20:00:29

Tags: `demo-ready` `play-start`

**Mechanism:** A parry ("blocking") is decided in the hit check, from the defender's parry command flags.
`defense_ground` (`src/HITCHECK.c`) parries a high or mid attack when `ds->cp->waza_flag[3]` (forward
tapped) is set, a low one with `waza_flag[4]` (down tapped), and a jump-in with `waza_flag[12]`;
`defense_sky` uses `waza_flag[5]` and `[6]` for air parries. For example:

```c
} else if (ds->cp->waza_flag[3] != 0) {
    blocking_point_count_up(ds);
    as->wu.hf.hit.player = 64;
```

This is a hook on `hit_check_main_process`, which runs the whole hit check at the end of each frame. The
new one sets player 2's five parry flags to 10 (at least the 9 that `blocking_term_tbl` needs for a parry
just after a guard), runs the original, and puts the old values back, so the command code never sees the
change:

```c
wf[3] = wf[4] = wf[5] = wf[6] = wf[12] = 10;
hit_check_main_process_orig();
wf[3] = f3; ...
```

It skips this while `plw[1].cp` is still 0 (before `cmd_init` first runs).

**Evidence:** `waza_flag[3..6, 12]` are only read in `src/HITCHECK.c` and `src/cmd_main_2.c` (where the
command code keeps only the newest parry flag). Projectiles hitting a fighter are judged in the same pass.
`sf3_cheat.py` found no moved code or data. `git apply --check` against main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-15): works.
- Player 2 still can't parry where the game forbids it: while dizzy (`py->flag`), in moves that set the
  `spmv_ng_flag` parry bits, when `guard_flag & 2`, or against attacks whose `att.guard` has no parry
  bits (such as throws).
- Throws: `check_blocking_flag` also reads `waza_flag[3]` and `[4]`, so player 2 counts as "parrying"
  when a throw lands and can't tech it (`hazusenai_flag`).
- Player 2 gets the parry score, Super Art gauge and grade points for every parry.
- Works for player 2 whether human or CPU, including the attract-mode demo.
- Can't be built together with "Every attack hits the opponent no matter where they are" (both hook
  `hit_check_main_process`).

## Can always do a super art

**Source diff:** `patches/can-always-do-a-super-art.diff`
**BPS:** `sf3_ggpatch/can-always-do-a-super-art/` (simm1.0-.3)
**Changes:** 101 bytes. 06700000-06700053: the new `Player_control`. 21 bytes outside: its address in the literal
pools of `Game2_1` and the `debug_play*_move` routines.
**Recorded:** 2026-11-15 20:01:48

Tags: `demo-ready` `play-start`

**Mechanism:** The 3rd Strike version of FF2 "Spells cost no MP in battle" and EarthBound "PSI costs no
PP". Each fighter's gauge is a `SA_WORK` in `super_arts[2]`: `store` is the number of full stocks (up to
`store_max`) and `gauge.s.h` the part-filled bar. When the last stock fills, `add_super_arts_gauge`
(`src/PLSGAUGE.c`) does:

```c
wk->store = wk->store_max;
if (wk->gauge_type == SA_GAUGE_TIMER) {
    wk->gauge.s.h = wk->gauge_len;
} else {
    wk->gauge.i = 0;
}
```

This is a hook on `Player_control` (`src/plcntset_2.c`), which runs both fighters once per fight frame.
The new one does the same as the code above for both fighters, then runs the original. It leaves a
gauge alone while `sa->ok == -1` (a Super Art is running), so the state machines in `sag_normal` and
`sag_timer` (`src/PLMAIN.c`) can finish the art and take the stock; it is refilled on the next frame.
It does nothing in bonus stages (`Bonus_Game_Flag`), where the game gives no gauge either.

**Evidence:** `plw[i].sa` is `&super_arts[i]` (`src/PLCNTDAT.c`). EX moves need `store != 0` or
`gauge.s.h >= 40` (`eag_union`); a full store covers both. `sf3_cheat.py` found no moved code or data.
`git apply --check` against main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-15): works.
- Both fighters, player or CPU, have full gauges, so the CPU uses Super Arts and EX moves all the time.
- Timer-type arts (`SA_GAUGE_TIMER`, such as Yun's Genei-Jin) still drain while running; the bar is full again as soon as they end.
- The gauge flash and "MAX" lettering should play once when the gauge is first filled, then stay.
- Gill's Resurrection (`SA_GAUGE_REBIRTH`) still works only once per round: after it, `sag_rebirth`
  stays in `SA_REBIRTH`.

## Every hit stuns at once

**Source diff:** `patches/every-hit-stuns.diff`
**BPS:** `sf3_ggpatch/every-hit-stuns/` (simm1.0-.3)
**Changes:** 125 bytes. 06700000-06700073: the new `setup_catch_atthit`, `Player_damage` and
`subtract_dm_vital_aiuchi`. 065EAF89: the `Player_damage` entry of the jump table in `data/PLMAIN_tbl.c`.
06125A01, 06116F05, 06118CF1: the addresses of `setup_catch_atthit` and `subtract_dm_vital_aiuchi` in
the literal pools of `catch_cg_type_check`, `plcnt_move` and `plcnt_b_move` (3 bytes each).
**Recorded:** 2026-11-15 20:04:14

Tags: `demo-ready` `play-start`

**Mechanism:** The 3rd Strike version of EarthBound "Every enemy starts each battle feeling strange". Stun is added to the stun gauge (`py->now.quantity.h`) in three
places, and a fighter becomes dizzy when it reaches `py->genkai`:

```c
} else if (wk->py->flag == 0) {
    wk->py->now.quantity.h += wk->wu.dm_piyo;
    if (wk->py->now.quantity.h >= wk->py->genkai) {
        wk->py->now.timer = 0;
        wk->py->flag = 1;
    }
}
```

That is `subtract_dm_vital` and `subtract_dm_vital_aiuchi` (`src/PLPDM.c`, hits and trades) and
`subtract_cu_vital` (`src/PLPCA.c`, throws). `dm_piyo` is set earlier by the hit check
(`set_damage_and_piyo`, `effect_at_vs_player_dm`) and by `setup_catch_atthit` for throws. Those functions
and `subtract_dm_vital` and `subtract_cu_vital` have short calls from their own files, so the hooks are
on the functions around them, the same three as in "Player 1 never takes damage": `Player_damage`
(reached only from the jump table in `data/PLMAIN_tbl.c`; on the first frame of a hit, before it calls
`subtract_dm_vital`), `subtract_dm_vital_aiuchi`, and `setup_catch_atthit` (after the original). Each does:

```c
if (wk->wu.dm_piyo != 0) {
    wk->wu.dm_piyo = wk->py->genkai;
}
```

Hits that add no stun (guarded and parried hits set `dm_piyo = 0`) are left alone.

**Evidence:** `grep` finds `quantity.h += wk->wu.dm_piyo` only in those three functions. `sf3_cheat.py`
found no moved code or data. `git apply --check` against main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-15): works.
- Both fighters, player or CPU. The first hit that adds any stun makes the defender dizzy (once they
  land or the combo ends, as for a normal stun).
- While dizzy (`py->flag`), no stun is added, so a dizzy fighter can be hit freely; the next stun
  comes with the first stunning hit after they recover.
- Mashing still shortens the dizzy time as usual.

## Stun never builds up

**Source diff:** `patches/stun-never-builds-up.diff`
**BPS:** `sf3_ggpatch/stun-never-builds-up/` (simm1.0-.3)
**Changes:** 100 bytes. 06700000-06700063: the new `setup_catch_atthit`, `Player_damage` and
`subtract_dm_vital_aiuchi`. 065EAF89: the `Player_damage` entry of the jump table in `data/PLMAIN_tbl.c`.
06125A01, 06116F05, 06118CF1: the addresses of `setup_catch_atthit` and `subtract_dm_vital_aiuchi` in
the literal pools of `catch_cg_type_check`, `plcnt_move` and `plcnt_b_move` (3 bytes each).
**Recorded:** 2026-11-15 20:04:14

Tags: `demo-ready` `play-start`

**Mechanism:** The opposite of "Every hit stuns at once", with the same hooks. Stun is added to the stun gauge (`py->now.quantity.h`) in three
places, and a fighter becomes dizzy when it reaches `py->genkai`:

```c
} else if (wk->py->flag == 0) {
    wk->py->now.quantity.h += wk->wu.dm_piyo;
    if (wk->py->now.quantity.h >= wk->py->genkai) {
        wk->py->now.timer = 0;
        wk->py->flag = 1;
    }
}
```

That is `subtract_dm_vital` and `subtract_dm_vital_aiuchi` (`src/PLPDM.c`, hits and trades) and
`subtract_cu_vital` (`src/PLPCA.c`, throws). `dm_piyo` is set earlier by the hit check
(`set_damage_and_piyo`, `effect_at_vs_player_dm`) and by `setup_catch_atthit` for throws. Those functions
and `subtract_dm_vital` and `subtract_cu_vital` have short calls from their own files, so the hooks are
on the functions around them, the same three as in "Player 1 never takes damage": `Player_damage`
(reached only from the jump table in `data/PLMAIN_tbl.c`; on the first frame of a hit, before it calls
`subtract_dm_vital`), `subtract_dm_vital_aiuchi`, and `setup_catch_atthit` (after the original). Each does:

```c
if (wk->wu.dm_piyo != 0) {
    wk->wu.dm_piyo = 0;
}
```

Hits that add no stun (guarded and parried hits set `dm_piyo = 0`) are left alone.

**Evidence:** `grep` finds `quantity.h += wk->wu.dm_piyo` only in those three functions. `sf3_cheat.py`
found no moved code or data. `git apply --check` against main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-15): works.
- Both fighters, player or CPU. Nobody can be dizzied, and the stun gauge stays empty.
- This uses the same hooks as "Player 1 never takes damage" and "Every hit stuns at once", so it can't be
  built together with them as is.

## The game runs at half speed

**Source diff:** `patches/half-speed.diff`
**BPS:** `sf3_ggpatch/half-speed/` (simm1.0-.3)
**Changes:** 92 bytes. 06700000-06700047: the new `set_EXE_flag`. 27 bytes outside: its address in the
literal pools of `Game2_1`, `Game08`, `Title` and the `debug_play*_move` routines.
**Recorded:** 2026-11-15 20:05:21

Tags: `interesting` `demo-ready` `play-start` `video-ready`

**Mechanism:** The 3rd Strike version of the half-speed cheats in Tetris, SMB3, Metroid, ALTTP, Super
Metroid and OoT. The KO slow motion works by skipping frames: `set_EXE_flag` (`src/SLOWF.c`) runs at the
start of each fight frame and does

```c
EXE_flag = Game_timer % (SLOW_flag + 1);
```

and fighters, effects, the health bars and the round clock only run when `EXE_flag` is 0. This is a hook:
the new `set_EXE_flag` runs the original, then, when no slow motion is playing (`SLOW_flag == 0`) and the
game isn't paused, sets

```c
EXE_flag = Game_timer % 2;
```

the same as `SLOW_flag` 1. The KO slow motion (`SLOW_flag` 1 and up) is left as it was.

**Evidence:** `EXE_flag` is read by `Player_control`, `vital_cont_main`, `src/count.c` (the round
clock) and over 100 effect routines. The screen, scrolling and sprites still update every frame, as in
the KO slow motion. `sf3_cheat.py` found no moved code or data. `git apply --check` against main:
applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-15): works.
- Movement is not smoothed: each picture is shown for 2 frames, so it looks choppier than real slow
  motion.
- Input is read every frame, but fighters only act every other frame. Special move timing windows are
  counted in fighter frames, so they feel twice as long.
- Also applies to the attract-mode fight demo (`Title` calls `set_EXE_flag`) and bonus stages.

## Time moves only while any controller input is held

**Source diff:** `patches/time-moves-only-with-input.diff`
**BPS:** `sf3_ggpatch/time-moves-only-with-input/` (simm1.0-.3)
**Changes:** 93 bytes. 06700000-06700043: the new `set_EXE_flag`. 27 bytes outside: its address in the
literal pools of `Game2_1`, `Game08`, `Title` and the `debug_play*_move` routines.
**Recorded:** 2026-11-15 20:06:14

Tags: `interesting` `demo-ready` `play-start` `video-ready`

**Mechanism:** The 3rd Strike version of the "Superhot" cheats (Metroid, SMB3, ALTTP, SMW and SM64: time
moves only while a button is held). It uses the same switch as "The game runs at half speed": objects
only run in a fight frame when `EXE_flag` (set by `set_EXE_flag`, `src/SLOWF.c`) is 0. The new
`set_EXE_flag` runs the original, then stops this frame when neither player touches the lever or a
button:

```c
if (Demo_Flag && ((p1sw_0 | p2sw_0) & 0x3FF) == 0) {
    EXE_flag = 1;
}
```

`p1sw_0` and `p2sw_0` are this frame's inputs (lever bits 0x00F, the six buttons 0x3F0). `Demo_Flag` is 0
in attract mode, so the demo fight still plays.

**Evidence:** `EXE_flag` gates `Player_control`, `vital_cont_main`, the round clock in `src/count.c`
and the effect routines. `sf3_cheat.py` found no moved code or data. `git apply --check` against main:
applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-15): works.
- Either player's input moves time for both. Against the CPU, the CPU acts only while the human holds
  something.
- The round clock stops too, so a round never times out while nobody touches the controls.
- Start and coin don't count as input.
- Before "Fight!", `Player_control` runs anyway while both fighters are in their set-up step, so the
  intro poses may still play.

## Player 1 freezes the opponent by holding Start

**Source diff:** `patches/p1-start-freezes-player-2.diff`
**BPS:** `sf3_ggpatch/p1-start-freezes-player-2/` (simm1.0-.3)
**Changes:** 37 bytes. 06700000-06700027: the new `player_mv_4000`. 065EAF81: its entry in the
`routine_no[0]` jump table `plmain_lv_00` (`data/PLMAIN_tbl.c`).
**Recorded:** 2026-11-15 20:06:45

Tags: `interesting` `demo-ready` `play-start` `video-ready`

**Mechanism:** The 3rd Strike version of OoT "Freeze time for enemies by holding L". Start is the only
spare button in a fight. `player_mv_4000` (`src/PLMAIN.c`) is a fighter's whole frame once the round has
started: it reads the lever (or the CPU's virtual lever), runs hit stop or the current state through
`plmain_lv_02[routine_no[1]]`, the timers and the gauges. This is a hook: the new one returns at once for
player 2 while player 1 holds Start:

```c
if (wk->wu.id == 1 && (p1sw_0 & BUTTON_START)) {
    return;
}
player_mv_4000_orig(wk);
```

**Evidence:** `player_mv_4000` is only reached through `plmain_lv_00`. `BUTTON_START` is 0x1000 in
`p1sw_0` (`include/work.h`). `sf3_cheat.py` found no moved code or data. `git apply --check` against
main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-15): works.
- Player 2 (human or CPU) stops in place, in mid-air too, with the animation held. Player 2 can still
  be hit: the hit lands, and the reaction plays when Start is let go.
- Player 2's projectiles and other effects keep moving.
- Player 2's inputs are not read while frozen, so a special motion started before can't finish.
- If Start does anything else in a fight on this board, it still does.
- Can't be built together with "The floor is a conveyor belt" (both diffs add to the end of
  `src/PLMAIN.c`).

## Every hit plays the KO slow motion

**Source diff:** `patches/every-hit-plays-ko-slow-motion.diff`
**BPS:** `sf3_ggpatch/every-hit-plays-ko-slow-motion/` (simm1.0-.3)
**Changes:** 58 bytes. 06700000-0670003B: the new `Player_damage`. 065EAF89: its entry in the jump table
`plmain_lv_02` (`data/PLMAIN_tbl.c`).
**Recorded:** 2026-11-15 20:07:23

Tags: `interesting` `demo-ready` `play-start` `video-ready`

**Mechanism:** The 3rd Strike version of SMW "Bullet Time for Banzai Bill". A KO calls
`set_conclusion_slow` (`src/SLOWF.c`), which sets `SLOW_timer = 95`; `set_EXE_flag` then eases
`SLOW_flag` from slow back to normal through `slow_timer_to_flag` as the timer runs down. This is a hook
on `Player_damage` (`src/PLPDM.c`, the defender's state while hit or guarding, reached only through
`plmain_lv_02`). On the first frame of a clean hit it starts the same slow motion, then runs the original:

```c
if (wk->wu.routine_no[3] == RN3_START && wk->wu.dm_guard_success == -1 && wk->wu.dm_vital != 0) {
    set_conclusion_slow();
}
Player_damage_orig(wk);
```

**Evidence:** the hit check sets `dm_guard_success = -1` for a hit, and the guard or parry number when the
hit was blocked (`src/HITCHECK.c`), so blocked hits and parries don't slow the game. Damage is still 0 at
that point only for hits that do none. `sf3_cheat.py` found no moved code or data. `git apply --check`
against main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-15): works.
- Each hit restarts the 95-frame slow-down, so a long combo plays in slow motion all the way.
- The round clock also slows while it plays.
- Throws don't go through `Player_damage`, so they don't slow the game (unless they KO).

## Hold Start to pause, press a button to step one frame

**Source diff:** `patches/start-pauses-buttons-step.diff`
**BPS:** `sf3_ggpatch/start-pauses-buttons-step/` (simm1.0-.3)
**Changes:** 111 bytes. 06700000-06700053: the new `set_EXE_flag`. 27 bytes outside: its address in the
literal pools of `Game2_1`, `Game08`, `Title` and the `debug_play*_move` routines.
**Recorded:** 2026-11-15 20:09:40

Tags: `interesting` `demo-ready` `curated` `play-start` `video-ready`

**Mechanism:** The 3rd Strike version of ALTTP "L pauses the game, R steps one frame". The board has no L
and R, and Start is the only button a fighter doesn't use, so pausing is "hold player 1's Start" and
stepping is "press any of player 1's six buttons while holding Start". There is no free RAM for a
toggle, which is why Start has to be held. It uses the same switch as "The game runs at half speed":
fight objects only run when `EXE_flag` is 0. The new `set_EXE_flag` (`src/SLOWF.c`) runs the original,
then:

```c
if (Demo_Flag && (p1sw_0 & BUTTON_START)) {
    if (~p1sw_1 & p1sw_0 & BUTTON_SHOTS) {
        EXE_flag = 0;       /* a button went down this frame: run one frame */
    } else {
        EXE_flag = 1;       /* paused */
    }
}
```

**Evidence:** `p1sw_0` / `p1sw_1` are this and last frame's inputs, `BUTTON_START` 0x1000 and
`BUTTON_SHOTS` 0x3F0 (`include/work.h`). `EXE_flag` gates `Player_control`, the health bars, the round
clock and the effects. `sf3_cheat.py` found no moved code or data. `git apply --check` against main:
applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-15): works.
- The button that steps a frame is also a real press for player 1's fighter in that frame (it may start
  an attack). Pressing a button player 1's fighter is already holding doesn't step.
- A step also runs a frame that the KO slow motion would have skipped.
- Off in attract mode (`Demo_Flag` is 0).
- The screen still updates while paused (the camera and stage animation may still move).

## Fighters walk twice as fast

**Source diff:** `patches/fighters-walk-twice-as-fast.diff`
**BPS:** `sf3_ggpatch/fighters-walk-twice-as-fast/` (simm1.0-.3)
**Changes:** 112 bytes. 06700000-0670006B: the new `Normal_03000` and `Normal_04000`. 065EBB41, 065EBB45:
their entries in the `routine_no[2]` jump table `plpnm_lv_00` (`data/PLPNM_tbl.c`).
**Recorded:** 2026-11-15 20:10:39

Tags: `demo-ready` `play-start` `video-ready`

**Mechanism:** The 3rd Strike version of the "runs twice as fast" cheats (Ness, Link, Cecil, SM64 Mario,
SMB2). `check_F_R_walk` (`src/PLS01.c`) starts a walk with `routine_no[2]` 3 (forward) or 4 (back).
Those states, `Normal_03000` and `Normal_04000` (`src/PLNORMAL.c`), move the fighter by the walk
speed from the character's move data each frame:

```c
case N03_MOVE:
    cal_mvxy_speed(&wk->wu);
    add_mvxy_speed(&wk->wu);
    char_move(&wk->wu);
```

These are hooks: the new ones run the original, then, if the fighter is still walking, call
`add_mvxy_speed` (`src/PLS02.c`) once more, which adds the same speed to the position again.

**Evidence:** both states are reached only through `plpnm_lv_00`. `add_mvxy_speed` adds `mvxy.a[0].sp`
to `xyz[0].cal` in the facing direction, and `mvxy.a[1].sp` (0 for a walk) to the height.
`sf3_cheat.py` found no moved code or data. `git apply --check` against main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-15): works.
- The walk animation plays at its normal rate, so fighters slide a little.
- Both fighters, player or CPU. Dashes, jumps and the steps of moves are not changed.
- Characters whose walk is not states 3 and 4 (if any) are not changed.
- Can't be built together with "Low gravity: jumps go twice as high" (both diffs add to the end of
  `src/PLNORMAL.c`).

## Jump again in mid-air

**Source diff:** `patches/jump-again-in-mid-air.diff`
**BPS:** `sf3_ggpatch/jump-again-in-mid-air/` (simm1.0-.3)
**Changes:** 149 bytes. 06700000-0670009B: the new `check_air_jump`. 0611B5A9: its address in the
literal pool of `nm_18000`.
**Recorded:** 2026-11-15 20:12:08

Tags: `demo-ready` `play-start` `video-ready`

**Mechanism:** The 3rd Strike version of the Metroid, SMB2, SMB3 and Super Metroid "Jump again in
mid-air". `nm_18000` (`src/PLS00.c`) checks a jumping fighter's inputs each frame, and last calls
`check_air_jump` (`src/PLS01.c`). That starts the air jump only for the characters that have one
(`spmv_ng_table` bit 0x80000 clear), once per jump (`extra_jump`), and only above height 48:

```c
if (wk->spmv_ng_flag & 0x80000) return 0;
if (wk->extra_jump) return 0;
...
wk->wu.routine_no[2] = 53;
```

This is a hook. The new `check_air_jump` runs the original first, so a character with its own air jump
still does it. Otherwise, while jumping (`pat_status` 20-30) a new press of up (`cp->sw_now &
CMD_LV_UP`) starts a new jump from where the fighter is: `routine_no[2]` 21, 22 or 23 (forward,
straight, back, the same states `Normal_53000` goes to after its air jump) with `routine_no[3]` at
`RN3_START`, so `Normal_18000` sets up the jump's animation and full speed again. It uses the lever
direction the same way `Normal_53000` does (`check_jump_rl_dir`).

**Evidence:** `check_air_jump` is only called from `nm_18000` in `src/PLS00.c`. `cp->sw_now` is the
newly pressed inputs (`sw_0 & ~sw_old`, `src/cmd_main_2.c`). `Normal_18000` is states 18-26 in
`plpnm_lv_00`, and uses `jpdat_tbl`, which is shared by all characters. `sf3_cheat.py` found no moved
code or data. `git apply --check` against main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-15): works.
- No limit: pressing up again and again climbs to the top of the screen.
- Only when `nm_18000` gets to `check_air_jump`: not during an air attack, and an attack or special
  input in the same frame comes first. Up must be pressed again (holding it does nothing).
- Both fighters, player or CPU (the CPU rarely presses up in the air).
- There is no jump-start (squat) animation in the air; the jump animation restarts.

## Low gravity: jumps go twice as high

**Source diff:** `patches/low-gravity.diff`
**BPS:** `sf3_ggpatch/low-gravity/` (simm1.0-.3)
**Changes:** 76 bytes. 06700000-06700033: the new `Normal_18000`. 065EBB7D-065EBB9D: its 9 entries
(states 18-26) in the `routine_no[2]` jump table `plpnm_lv_00` (`data/PLPNM_tbl.c`).
**Recorded:** 2026-11-15 20:12:50

Tags: `demo-ready` `play-start` `video-ready`

**Mechanism:** The 3rd Strike version of SMB3 "Low gravity" and Super Metroid "Samus jumps much higher".
Every jump (states 18-26) starts in `Normal_18000` (`src/PLNORMAL.c`), which reads the jump's speeds
from the character's move data:

```c
case RN3_START:
    ...
    setup_mvxy_data(&wk->wu, jpdat_tbl[wk->wu.routine_no[2] - 18][1]);
    add_mvxy_speed(&wk->wu);
```

`mvxy.a[1].sp` is the up speed and `mvxy.d[1].sp` is what `cal_mvxy_speed` (`src/PLS02.c`) adds to it
each frame (gravity, a negative number). This is a hook: the new `Normal_18000` runs the original, and
on the jump's first frame halves `mvxy.d[1].sp`. With the same take-off speed and half the gravity, a
jump goes twice as high and stays in the air twice as long.

**Evidence:** `Normal_18000` is reached only through `plpnm_lv_00`. Landing is found by height
(`jumping_union_process` in `src/PLS01.c`), not by animation time. `sf3_cheat.py` found no moved code
or data. `git apply --check` against main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-15): works.
- Both fighters. Normal, high and super jumps; not air jumps, wall jumps, jumping specials or being
  knocked into the air.
- The jump animation may reach its end before landing and hold its last frame.
- An attack in the air keeps the low gravity unless the move sets its own speeds.
- Jumps may go above the top of the screen.
- Can't be built together with "Fighters walk twice as fast" (both diffs add to the end of
  `src/PLNORMAL.c`).

## Fighters face away from each other

**Source diff:** `patches/fighters-face-away.diff`
**BPS:** `sf3_ggpatch/fighters-face-away/` (simm1.0-.3)
**Changes:** 06700000-0670002B: the new `set_rl_waza`. 0611788D, 06118FE1: its address in the literal
pools of `move_player_work` and `move_player_work_bonus`. 0611D0C0-0611D0C5: `check_hurimuki` (in place).
**Recorded:** 2026-11-15 20:13:35

Tags: `interesting` `demo-ready` `play-start` `video-ready`

**Mechanism:** The 3rd Strike version of the "Enemies face away" cheats (SMB2, SMB3, ALTTP, SMW, OoT).
Each frame `set_rl_waza` (`src/PLS01.c`) works out which way each fighter should face (`rl_waza`), from
where the opponent is:

```c
dx = wk->wu.xyz[0].disp.pos - em->wu.xyz[0].disp.pos;
if (dx > 0) wk->wu.rl_waza = 0; else wk->wu.rl_waza = 1;
```

When `rl_waza` differs from the facing flag `rl_flag`, the fighter turns round (`check_rl_flag`,
`check_hurimuki`). This is a hook: the new `set_rl_waza` runs the original, then flips `rl_waza`
(`^= 1`), so each fighter turns to face away from the other.

A second check, `check_hurimuki` (`src/PLS01.c`), decides when a standing, walking or crouching
fighter turns round (`check_turn_to_back`). It works out the facing from the positions itself, not
from `rl_waza`:

```c
s16 result = wk->xyz[0].disp.pos - em->old_pos[0];
```

With only `rl_waza` flipped, the two disagreed: one turned the fighter away and the other turned
them back, so the fighters flickered between facings. The subtraction is now the other way round
(`em->old_pos[0] - wk->xyz[0].disp.pos`, in place, same size), so `check_hurimuki` agrees with the
flipped `rl_waza`. The flip now also applies in the bonus stages, except the car stage, which has
its own facing code; `check_hurimuki` is not used there.

(Fixed on 2026-11-15: the first version flipped only `rl_waza`, and the fighters flickered.)

**Evidence:** `set_rl_waza` is only called from `src/PLCNT2.c` and `src/plcntset_2.c`, for both
fighters each frame. In the car stage (`BONUS_CAR`) it uses the lever, so the flip is skipped there.
`check_hurimuki` is only called from `check_turn_to_back`.
`sf3_cheat.py` found no moved code or data. `git apply --check` against main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-16): works.
- "Forward" is away from the opponent, so walking, dashing, blocking and motion inputs are mirrored.
  Projectiles fly away from the opponent. Back-facing attacks and crossed-up jumps can still hit.
- Both fighters, player or CPU. The CPU may play badly.
- Moves that set the facing themselves (some throws, intros and win poses) may face the usual way for
  a moment.
- After being hit, a fighter is set to face the attacker (from the hit's direction, `dm_rl`), then
  turns away again: one turn, not a flicker.
- The CPU's own facing checks (`src/Com_Sub.c`) are not changed.

## Fighters walk through each other

**Source diff:** `patches/fighters-walk-through-each-other.diff`
**BPS:** `sf3_ggpatch/fighters-walk-through-each-other/` (simm1.0-.3)
**Changes:** 26 bytes. 06700000-06700017: the new `check_body_touch`. 0611684D, 06118939: its address in
the literal pools of `Player_control` and `Player_control_bonus`.
**Recorded:** 2026-11-15 20:14:16

Tags: `interesting` `demo-ready` `play-start` `video-ready`

**Mechanism:** The 3rd Strike version of EarthBound "Ness walks through people" and ALTTP "Enemies pass
through Link". Each fight frame `check_body_touch` (`src/PLS02.c`) checks whether the two fighters'
push boxes (`h_hos->hos_box[0]`) overlap, and if so moves them apart:

```c
meri = hit_check_subroutine(&p1w->wu, &p2w->wu, &p1w->wu.h_hos->hos_box[0], &p2w->wu.h_hos->hos_box[0]);
...
p1w->wu.xyz[0].disp.pos += meri * (p1w->micchaku_flag != 1);
p2w->wu.xyz[0].disp.pos -= meri * (p2w->micchaku_flag != 2);
```

This is a hook that replaces it: the new `check_body_touch` only does what the original does when the
boxes don't overlap (`hos_em_flag = 0` for both), so the fighters are never pushed apart.

**Evidence:** `check_body_touch` is only called from `Player_control` (`src/plcntset_2.c`) and
`Player_control_bonus` (`src/PLCNT2.c`). The bonus stage with the car uses `check_body_touch2`,
which is not changed. `sf3_cheat.py` found no moved code or data. `git apply --check` against main:
applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-16): works.
- Fighters can stand in the same place and walk past each other; they then turn round as after a jump
  over.
- Hits still push the fighters apart (`check_damage_hosei`, not changed).
- A fighter in the corner can't be pushed out by the other's body, and the other can walk into the
  corner past them.

## Slippery floors: fighters slide after walking, dashing, jumping and getting hit, and sometimes fall

**Source diff:** `patches/slippery-floors.diff`
**BPS:** `sf3_ggpatch/slippery-floors/` (simm1.0-.3)
**Changes:** 559 bytes. 06700000-0670023D: the new `player_mv_4000`. 065EAF81: its entry in the
`routine_no[0]` jump table `plmain_lv_00` (`data/PLMAIN_tbl.c`).
**Recorded:** 2026-11-15 20:15:30

Tags: `interesting` `demo-ready` `curated` `play-start` `video-ready`

**Mechanism:** The 3rd Strike version of the SMB2, SMB3, ALTTP and OoT "slippery floors" cheats.
`player_mv_4000` (`src/PLMAIN.c`) runs a fighter for one frame of the fight (standing, walking,
jumping, attacking, being hit), through `plmain_lv_02[routine_no[1]]`. This is a hook: the new
`player_mv_4000` notes the position (`xyz[0].cal`, 16.16), runs the original, and works out how far
the game moved the fighter sideways this frame. On the ground, it moves the fighter by its own speed
instead (kept in `pt_free[8-9]`, an unused part of the player work, in 1/256 pixels a frame). That
speed eases toward the game's movement by 1/16 of the difference a frame, when speeding up, slowing
down or turning alike. In the air, the speed just follows the
game's movement, so a landing carries the jump's speed into the slide.

Over time the fighter covers the same distance as without the cheat, just later: a steady walk
gives the same walking speed. From a standstill the fighter speeds up into the walk over about
a second, and after a stop slides on and comes to rest.

(Rewritten on 2026-11-16. The first version hooked only the standing state, `Normal_01000`, and
slid with the last `mvxy` speed. Walking moves by animation steps (`cg_add_xy`, `char_move` in
`src/CHARMOVE.c`), not by `mvxy`, and a landing goes through its own state first, so the fighter
stopped dead and then slid off. Changed again the same day: speeding up first used 1/4 of the
difference a frame; now it is 1/16 like slowing down, so walks start slowly too.)

**Falls (added 2026-11-17):** the hook also notes `routine_no[1]`, `routine_no[2]` and the height
(`xyz[1].disp.pos`) before running the original. A fall can happen when, in that frame:

- a fighter in the normal state (`PLAYER_NORMAL`), or in a normal jump attack (`PLAYER_ATTACK`
  with `routine_no[2] < ATTACK_SPECIAL`), goes from the air to the ground: a landing from a jump,
  a jump attack, an air block or a back dash that leaves the ground; or
- a fighter in a forward or back dash (`PLAYER_NORMAL`, `routine_no[2]` 5 or 6, `Normal_05000` /
  `Normal_06000`) leaves the dash state while still on the ground.

The roll uses each fighter's own random number, kept in `pt_free[10-11]`: a 16-bit LCG, `r = r *
25173 + 13849 + system_timer`, and a fall when `(r >> 8) < 13` (13 of 256, about 1 in 20). The first
version used the CPU's random table (`random_32_com`, `src/PLS02.c`, two calls in a row). Only 10 of
its 128 positions gave a fall, and the CPU's AI moves through that table on its own schedule, so a
fighter could go a long time without falling: the user saw only the CPU fall (2026-11-17). Changed
the same day. On a hit, the fighter is put in the damage state the way `setup_kuzureochi`
(`src/PLPDM.c`) does it, with damage reaction 89, the one a sweep uses (Ryu's `KAGAMI K A`,
`data/ryu_attr.c` row 25). On the next frame `Player_damage` runs `get_damage_reaction_data`, which
picks `dm_reaction_table[89]` (`Damage_16000`, knocked off the feet, then down and getting up). The
hook fills in what a hit would: `dmg_adrs` = the other fighter, `dm_attlv` 2, `dm_butt_type` 1,
`dm_plnum` = the fighter's own player number (for `parabora_own_table`), `dm_zuru` 7, `dm_koa` 0
(quick rise allowed), `dm_rl` set so the fighter keeps facing the same way and falls backward, and
no hit stop or shake. `dm_vital` is set to 0 so `subtract_dm_vital` adds no score; the hook takes 6
off `vital_new` itself (chip damage, about the chip of a heavy special; full life is 160 or 192),
but never below 0, so a fall can't KO.

Only while `Allow_a_battle_f` is set and neither fighter is KO'd (`dead_flag`), not during a
parry (`atemi_flag`) or hit stop.

**Evidence:** `player_mv_4000` is only called through `plmain_lv_00` (`data/PLMAIN_tbl.c`).
`check_lever_data` (input) and the state routine both run inside it, before `move_player_work`
(`src/plcntset_2.c`) pushes the fighters apart and keeps them on screen, so walls and the other
fighter still stop a slide. Not during hit stop (`hit_stop`, `dm_stop`; the speed is kept), not
while throwing or being thrown (`tsukami_f`, `tsukamare_f`; the speed is cleared), and not in bonus
stages. A jump of more than 32 pixels in one frame (a reset of the position) clears the speed.
No source uses `pt_free`. `sf3_cheat.py` found no moved code or data. `git apply --check` against
main: applies. For the falls: `Player_damage`, `get_damage_reaction_data`, `subtract_dm_vital`,
`check_bullet_damage`, `Damage_16000`, `buttobi_add_y_check`, `setup_butt_own_data`
(`src/PLS02.c`), `get_sky_dm_timer`, `dm_reaction_table` and `plpdm_lv_00`
(`data/PLPDM_tbl.c`), `add_arts_gauge` (`data/gauge.c`), `Max_vitality` (`src/mode_init.c`).

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-17): works, including the falls.
- A fall comes one frame after the landing or dash end, so the landing pose may show for a frame.
- Both fighters, player or CPU, can fall.
- The fall is a damage state: it can be juggled or hit on the ground like after a real sweep, and
  it counts as a hit for anything that checks the damage state. It doesn't add to the combo
  counter.
- A dash cut short by an attack doesn't roll (the fighter leaves the normal state).
- Every ground movement is smoothed: walks, dashes, attacks that step forward, and pushback from
  hits and blocks. Dashes start much slower and slide further: a short dash may be mostly slide. Attacks that step forward may whiff
  where they used to hit.
- A fighter who reverses direction slides the old way for a moment first.
- Both fighters, player or CPU.
- Can't be built together with "Each fighter's movement moves the other fighter", "The floor is a
  conveyor belt" or other cheats that add to the end of `src/PLMAIN.c`, without merging the diffs
  by hand.

## Slippery floors without the falls

**Source diff:** `patches/slippery-floors-no-falls.diff`
**BPS:** `sf3_ggpatch/slippery-floors-no-falls/` (simm1.0-.3)
**Changes:** 195 bytes. 06700000-067000C7: the new `player_mv_4000`. 065EAF81: its entry in the
`routine_no[0]` jump table `plmain_lv_00` (`data/PLMAIN_tbl.c`).
**Recorded:** 2026-11-18 01:28:50

Tags: `demo-ready` `play-start` `video-ready`

**Mechanism:** "Slippery floors" as it was before the random falls were added (its diff from
commit b46f710, 2026-11-16), as a separate cheat. It is listed right after the version with falls.
The 3rd Strike version of the SMB2, SMB3, ALTTP and OoT "slippery floors" cheats.
`player_mv_4000` (`src/PLMAIN.c`) runs a fighter for one frame of the fight (standing, walking,
jumping, attacking, being hit), through `plmain_lv_02[routine_no[1]]`. This is a hook: the new
`player_mv_4000` notes the position (`xyz[0].cal`, 16.16), runs the original, and works out how far
the game moved the fighter sideways this frame. On the ground, it moves the fighter by its own speed
instead (kept in `pt_free[8-9]`, an unused part of the player work, in 1/256 pixels a frame). That
speed eases toward the game's movement by 1/16 of the difference a frame, when speeding up, slowing
down or turning alike. In the air, the speed just follows the
game's movement, so a landing carries the jump's speed into the slide.

Over time the fighter covers the same distance as without the cheat, just later: a steady walk
gives the same walking speed. From a standstill the fighter speeds up into the walk over about
a second, and after a stop slides on and comes to rest.

(Rewritten on 2026-11-16. The first version hooked only the standing state, `Normal_01000`, and
slid with the last `mvxy` speed. Walking moves by animation steps (`cg_add_xy`, `char_move` in
`src/CHARMOVE.c`), not by `mvxy`, and a landing goes through its own state first, so the fighter
stopped dead and then slid off. Changed again the same day: speeding up first used 1/4 of the
difference a frame; now it is 1/16 like slowing down, so walks start slowly too.)

**Evidence:** `player_mv_4000` is only called through `plmain_lv_00` (`data/PLMAIN_tbl.c`).
`check_lever_data` (input) and the state routine both run inside it, before `move_player_work`
(`src/plcntset_2.c`) pushes the fighters apart and keeps them on screen, so walls and the other
fighter still stop a slide. Not during hit stop (`hit_stop`, `dm_stop`; the speed is kept), not
while throwing or being thrown (`tsukami_f`, `tsukamare_f`; the speed is cleared), and not in bonus
stages. A jump of more than 32 pixels in one frame (a reset of the position) clears the speed.
No source uses `pt_free`. `sf3_cheat.py` found no moved code or data. `git apply --check` against
main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-18): works.
- Fighters never slip and fall.
- Every ground movement is smoothed: walks, dashes, attacks that step forward, and pushback from
  hits and blocks. Dashes start much slower and slide further: a short dash may be mostly slide. Attacks that step forward may whiff
  where they used to hit.
- A fighter who reverses direction slides the old way for a moment first.
- Both fighters, player or CPU.
- Can't be built together with "Each fighter's movement moves the other fighter", "The floor is a
  conveyor belt", "Slippery floors ... and sometimes fall" or other cheats that add to the end of `src/PLMAIN.c`, without merging the diffs
  by hand.

## The floor is a conveyor belt

**Source diff:** `patches/conveyor-belt-floor.diff`
**BPS:** `sf3_ggpatch/conveyor-belt-floor/` (simm1.0-.3)
**Changes:** 75 bytes. 06700000-06700047: the new `Player_move`. 06117989, 06117AB9: its address in the
literal pools near `move_P1_move_P2` and `check_damage_hosei` (used by the inlined `move_P1_move_P2`
and `move_P2_move_P1`).
**Recorded:** 2026-11-15 20:16:33

Tags: `interesting` `demo-ready` `play-start` `video-ready`

**Mechanism:** The 3rd Strike version of the SMB2, SMB3 and ALTTP "conveyor belt" cheats. Each fight
frame `move_player_work` (`src/plcntset_2.c`) runs `Player_move` (`src/PLMAIN.c`) for each fighter,
then keeps them inside the screen:

```c
Player_move(&plw[0], processed_lvbt(p1sw_0));
if (bg_app_stop == 0 && bg_app == 0) {
    if (set_field_hosei_flag(&plw[0], scrr, 1)) {
        set_field_hosei_flag(&plw[0], scrl, 0);
```

This is a hook: the new `Player_move` moves a fighter who is on the ground 4 pixels to the right
(`xyz[0].disp.pos += 4`) every frame, then runs the original. The screen-edge check after it
stops them at the right edge.

**Evidence:** `Player_move` is only called from `src/plcntset_2.c`. A larger `xyz[0].disp.pos` is
further right (`set_field_hosei_flag` with `ix` 1 clamps against the right edge `scrr`). Only during
a battle (`Allow_a_battle_f`), not in bonus stages, not in the air, and not while throwing or being
thrown (`tsukami_f`, `tsukamare_f`). `sf3_cheat.py` found no moved code or data. `git apply --check`
against main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-16): works.
- Always to the right, at 4 pixels a frame (240 pixels a second). That is about as fast as a walk,
  so walking left barely moves or loses ground, and walking right is about twice as fast. Dashing
  or jumping is the way to go left.
- The camera follows, so both fighters drift to the right end of the stage and stay pinned there.
- Also moves fighters who are knocked down, stunned or in the KO animation, as long as they are on the
  ground.
- Can't be built together with "Player 1 freezes the opponent by holding Start" (both diffs add to the
  end of `src/PLMAIN.c`).
- Speed changed on 2026-11-16 from 1 pixel every other frame (30 pixels a second, which the user
  found too slow) to 8 times that. Not tested at the new speed.

## Every attack hits the opponent no matter where they are

**Source diff:** `patches/every-attack-hits-anywhere.diff`
**BPS:** `sf3_ggpatch/every-attack-hits-anywhere/` (simm1.0-.3)
**Changes:** 439 bytes. 06700000-067001A7: the new `hit_check_main_process`. 30 bytes outside: its
address in the literal pools of `Loop_Demo`, `Game2_3`, `Game08` and the `debug_play*_move`
routines.
**Recorded:** 2026-11-15 20:18:01

Tags: `interesting` `demo-ready` `play-start` `video-ready`

**Mechanism:** The 3rd Strike version of Zelda 1 "Sword hits every enemy on the screen" and the ALTTP and
OoT "Sword hits enemies across most of the screen". Once a frame `hit_check_main_process`
(`src/HITCHECK.c`) runs `attack_hit_check`, which tests each active attack box (`h_att->att_box`)
against the opponent's body and hand boxes with `hit_check_subroutine`. That places each box at the
work's position `xyz[0]`, `xyz[1]`:

```c
d0 = *hd1++;
d1 = *hd1++;
if (wk1->rl_flag) { d0 = -d0; d0 -= d1; }
d0 += wk1->xyz[0].disp.pos;
```

This is a hook. Before running the original, the new `hit_check_main_process` looks for a fighter
whose attack is active (`cg_ja.atix` and `att_hit_ok` set). It moves that fighter so the centre of
their first attack box is on the centre of the opponent's first body box (`h_bod->body_dm[0]`), in
both x and height. After the original, it puts the fighter back where they were, unless the hit check
itself moved them.

**Evidence:** `hit_check_main_process` is only called from other files (`src/Game_Main.c`, the
`debug_play` routines). Box layout (x, width, y, height) from `hit_check_subroutine` and
`include/structs.h`. The hit check doesn't draw anything, and the drawing position (`position_x`) was
already set by `add_next_position` in `Player_control`, earlier in the frame. Only during a battle (`Allow_a_battle_f`) and not in
bonus stages. `sf3_cheat.py` found no moved code or data. `git apply --check` against main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-16): works.
- Both fighters, player or CPU. If both attack in the same frame, only player 1's attack is moved.
- The hit spark appears on the opponent, but the attacker stays far away. Pushback after a hit works
  from the real distance.
- Blocking and parrying still work, and so do the usual rules (a low attack can still be jumped; an
  attack still needs the opponent to be hittable).
- Projectiles are not changed. The moved fighter can't be hit by projectiles in that frame where they
  really are.
- Can't be built together with "Player 2 automatically parries every attack" (both hook
  `hit_check_main_process`).

## Every throw grabs the opponent no matter where they are

**Source diff:** `patches/every-throw-grabs-anywhere.diff`
**BPS:** `sf3_ggpatch/every-throw-grabs-anywhere/` (simm1.0-.3)
**Changes:** 409 bytes. The new `hit_check_main_process` at 06700000. 30 bytes outside: its address in
the literal pools of `Loop_Demo`, `Game2_3`, `Game08` and the `debug_play*_move` routines.
**Recorded:** 2026-11-15 20:19:01

Tags: `demo-ready` `play-start` `video-ready`

**Mechanism:** The throw version of "Every attack hits the opponent no matter where they are" (same
idea). `hit_check_main_process` (`src/HITCHECK.c`) runs `catch_hit_check` when `ca_check_flag` is
set, which tests a fighter's throw box (`h_cat->cat_box`) against the opponent's "can be thrown" box
(`h_cau->cau_box`):

```c
mh = &mad->h_cat->cat_box[0];
...
sh = &sad->h_cau->cau_box[0];
...
if (hit_check_subroutine(mad, sad, mh, sh)) {
```

This is a hook. Before running the original, the new `hit_check_main_process` looks for a fighter
with an active throw box (`att_hit_ok` set and a box of non-zero width). It moves that fighter so the
centre of the throw box is on the centre of the opponent's box, in both x and height. After the
original, it puts the fighter back, unless the hit check moved them. Once a throw has caught, the
thrown fighter is placed next to the thrower each frame (`catch_hos_x` in `src/PLPCU.c`), so they are
pulled across the screen.

**Evidence:** `hit_check_main_process` is only called from other files. Only during a battle
(`Allow_a_battle_f`) and not in bonus stages. The rules in `catch_hit_check` still apply (can't throw
a fighter in hit stun, `tsukamarenai_flag`, and so on). `sf3_cheat.py` found no moved code or data.
`git apply --check` against main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-16): works.
- Both fighters, player or CPU. If both throw in the same frame, only player 1's throw is moved.
- Throws include command grabs (Hugo, Alex) and air throws. A normal throw input is still needed: the
  game only makes a throw box when the throw starts, and some characters' throw inputs may do a normal
  attack when far away.
- The thrown fighter may jump across the screen in one frame.
- Can't be built together with the other cheats that hook `hit_check_main_process` ("Player 2
  automatically parries every attack", "Every attack hits the opponent no matter where they are").

## Projectiles fly twice as fast

**Source diff:** `patches/projectiles-fly-twice-as-fast.diff`
**BPS:** `sf3_ggpatch/projectiles-fly-twice-as-fast/` (simm1.0-.3)
**Changes:** 148 bytes. 06700000-06700097: the new `effect_13_move`. 061B8871: its entry in the effect
jump table `effmovejptbl` (`data/EFFECT_tbl.c`).
**Recorded:** 2026-11-15 20:20:25

Tags: `demo-ready` `curated` `play-start` `video-ready`

**Mechanism:** The 3rd Strike version of the SMB1, SMB3, SMW, ALTTP and Zelda 1 "fly twice as fast"
cheats. Projectiles are effect 13 (`src/EFF13.c`, see "Worked example: Ryu throws a fireball" in
`docs/HOW_THE_GAME_WORKS.md`). Each frame `effect_13_move` runs the shell's own process from
`kind_of_tama_process`; most of them move the shell in their flight state like `kotp_00000`:

```c
case R1_MOVE:
    ...
    } else {
        add_mvxy_speed(&ewk->wu);
    }
    cal_mvxy_speed(&ewk->wu);
```

This is a hook: the new `effect_13_move` runs the original, and if the shell is still in flight
(`routine_no[1] == R1_MOVE`, no hit stop) and is a kind whose flight step is `add_mvxy_speed`
(kinds 0, 3, 5-9, 12, 15 and 16), calls `add_mvxy_speed` once more, so it moves twice as far each
frame.

**Evidence:** `effect_13_move` is reached only through `effmovejptbl`. The kinds were found by reading
each `kotp_*` routine's `R1_MOVE` case. Only on frames where the original moved the shell
(`EXE_flag` and `Game_pause` clear). `sf3_cheat.py` found no moved code or data. `git apply --check`
against main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-16): works.
- Both fighters' projectiles. Kinds 1, 2 (the tengu stones), 4, 10, 11, 13 and 14 are not changed;
  which characters use which kind was not checked.
- The animation runs at its normal rate. A shell's lifetime is in frames, so slow shells that end by
  time go twice as far.
- Homing shells (kind 6) turn at their normal rate, so they may miss more.
- Can't be built together with "Projectiles stay where they appear" (both hook `effect_13_move`).

## Projectiles stay where they appear

**Source diff:** `patches/projectiles-stay-where-they-appear.diff`
**BPS:** `sf3_ggpatch/projectiles-stay-where-they-appear/` (simm1.0-.3)
**Changes:** 97 bytes. 06700000-06700060: the new `effect_13_move`. 061B8871: its entry in the effect
jump table `effmovejptbl` (`data/EFFECT_tbl.c`).
**Recorded:** 2026-11-15 20:21:21

Tags: `demo-ready` `play-start` `video-ready`

**Mechanism:** The 3rd Strike version of ALTTP "Sword beams stay where they appear". Same place as
"Projectiles fly twice as fast": each frame `effect_13_move` (`src/EFF13.c`) runs the shell's process,
which moves it in its flight state (`routine_no[1] == R1_MOVE`). This is a hook: the new
`effect_13_move` saves the shell's position (`xyz[0].cal`, `xyz[1].cal`), runs the original, and if
the shell was and still is in flight, puts the position back. The shell still animates, counts down
its lifetime and can hit.

**Evidence:** `effect_13_move` is reached only through `effmovejptbl`. The hit, end and explosion
states (`R1_HIT`, `R1_VANISH`) are not changed, so a shell that hits or runs out plays its end
pattern as usual. `sf3_cheat.py` found no moved code or data. `git apply --check` against main:
applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-16): works.
- A fireball hangs in front of the fighter who threw it until it hits or its lifetime ends (999
  frames, about 16 seconds, for Ryu's). Most characters can't throw another one until then.
- All kinds of shell, including ones that work differently (Oro's tengu stones, falling shells); those
  stay where they are made too, which may look odd.
- Can't be built together with "Projectiles fly twice as fast" (both hook `effect_13_move`).

## No knockback from hits

**Source diff:** `patches/no-knockback-from-hits.diff`
**BPS:** `sf3_ggpatch/no-knockback-from-hits/` (simm1.0-.3)
**Changes:** 68 bytes. 06700000-06700043: the new `Player_damage`. 065EAF89: its entry in the
`routine_no[1]` jump table `plmain_lv_02` (`data/PLMAIN_tbl.c`).
**Recorded:** 2026-11-15 20:23:17

Tags: `interesting` `demo-ready` `play-start` `video-ready`

**Mechanism:** A fighter who is hit or blocks goes to `routine_no[1] = PLAYER_DAMAGE` (`set_struck_status`
and `set_guard_status` in `src/HITCHECK.c`), and `Player_damage` (`src/PLPDM.c`) runs the reaction,
whose movement data slides them away from the attacker. This is a hook: the new `Player_damage` saves
the fighter's sideways position (`xyz[0].cal`), runs the original, and if the fighter was and still is
on the ground and still in `PLAYER_DAMAGE`, puts the position back. So ground hits and blocks don't
push the fighter away.

**Evidence:** `Player_damage` is reached only through `plmain_lv_02`. Blocking is also
`PLAYER_DAMAGE` (`set_guard_status`). `sf3_cheat.py` found no moved code or data. `git apply --check`
against main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-16): works.
- Both fighters. Hits that launch still send the fighter flying (in the air the position isn't put
  back). A knocked-down fighter doesn't slide along the ground.
- The attacker still gets pushed back when the opponent is in the corner.
- Without knockback, combos and blockstrings stay at close range, so some moves combo that normally
  don't, and the opponent can't be pushed out of range.
- Can't be built together with the other cheats that hook `Player_damage` ("Player 1 never takes
  damage", "Every hit stuns at once", "Stun never builds up", "Every hit plays the KO slow motion").

## Blocking works holding either way

**Source diff:** `patches/block-holding-either-way.diff`
**BPS:** `sf3_ggpatch/block-holding-either-way/` (simm1.0-.3)
**Changes:** 33 bytes. 06700000-0670001B: the new `get_guard_direction`. 0608CB7D, 0608EE89, 0608F0F9: its
address in the literal pools of `set_caught_status`, `player_at_vs_player_dm` and
`effect_at_vs_player_dm`.
**Recorded:** 2026-11-15 20:25:06

Tags: `demo-ready` `play-start`

**Mechanism:** The 3rd Strike version of Zelda 1 and ALTTP "Shield blocks shots from any direction". When
a hit lands, `get_guard_direction` (`src/PLS02.c`) works out which way the defender must hold the
lever to block: 1 or 2 (away from the attacker), or 3 (either way). `defense_ground` and
`defense_sky` (`src/HITCHECK.c`) then test it against the lever (`saishin_lvdir`, 1 back or 2
forward):

```c
if (ds->saishin_lvdir & gddir) {
    as->wu.hf.hit.player = 0x20;
    ds->wu.routine_no[2] = 7;
```

This is a hook: the new `get_guard_direction` always returns 3, so holding the lever either way
(toward or away from the attacker, or the wrong way on a cross-up) blocks. The original already
returns 3 for a projectile that comes from behind.

**Evidence:** `get_guard_direction` is called from `src/HITCHECK.c`, `src/HITPLPL.c` and
`src/HITEFPL.c` only. Its result (`gddir`) is only used for the guard tests and
`check_guard_miss` (`src/Grade.c`, the grade's "missed a block" count). Not in bonus stages.
`sf3_cheat.py` found no moved code or data. `git apply --check` against main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-16): works.
- Both fighters, player or CPU.
- The fighter still needs to be able to block (not attacking or in the air without air block), and
  high/low still matters.
- Walking forward toward an attack now blocks it, so it is much harder to hit a fighter who is moving
  at all.

## Hold Start when picking a character to play as Gill or Shin Akuma

**Source diff:** `patches/gill-and-shin-akuma-selectable.diff`
**BPS:** `sf3_ggpatch/gill-and-shin-akuma-selectable/` (simm1.0-.3)
**Changes:** 213 bytes. The new `Sel_PL_3rd` at 06700000. 0619547D: its address in the constant copy of
`Sel_PL_Jmp_Tbl` (the nearest symbol is `Face_Order_Data`).
**Recorded:** 2026-11-15 20:29:24

Tags: `demo-ready` `curated` `play-start`

**Mechanism:** The 3rd Strike version of FF2 "New game: <character> is in the party". On the select
screen, `Sel_PL_3rd` (`src/sel_pl.c`) runs `Sel_PL_Sub`, which sets the character from the face grid
when a button is pressed:

```c
Sel_PL_Complete[PL_id] = 1;
My_char[PL_id] = ID_of_Face[Cursor_Y[PL_id]][Cursor_X[PL_id]];
```

The grid (`Face_Cursor_Data`, `data/Sel_Data.c`) has no Gill (`PL_GILL`, 0) or Shin Gouki
(`PL_GOUKI2`, 15). This is a hook: the new `Sel_PL_3rd` runs the original, and on the frame a
character is confirmed in a paid game with that player's Start held, it changes `My_char` to Shin
Gouki if it was Akuma and to Gill otherwise. It then does the same super-art and boss-intro reset that
`Sel_PL_Sub` does when the character changes.

**Evidence:** `Sel_PL_3rd` is only reached through `Sel_PL_Jmp_Tbl` in `Sel_PL`. Gill and Shin
Gouki are full fighters: the CPU uses them (`EM_Cand.c`, `Com_Pl.c`), and `PLMAIN.c`, `pow_pow.c`
and `plcntset_2.c` handle Shin Gouki as a player. Fighter numbers from `include/fighter.h`.
`sf3_cheat.py` found no moved code or data. `git apply --check` against main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-16): works.
- Hold Start, then press the punch or kick button that picks the colour.
- The select screen still shows the face you picked. The change shows from the super-art screen or the
  VS screen on.
- Gill's super-art list may not be like the others' (the CPU always gives him art 1). Picking art 2 or 3
  with Gill may not work.
- In single-player, the CPU's opponents and the boss order may act oddly (Gill against Gill).
- After a continue, the "same CPU opponent" check runs before the change.
- Not in the attract demo.

## Skip the boot screens, the logos and the opening movie

**Source diff:** `patches/skip-logos-and-opening.diff`
**BPS:** `sf3_ggpatch/skip-logos-and-opening/` (simm1.0-.3)
**Changes:** 895 bytes. The new `mode_init_task` at 06700000-0670038F, `CAPCOM_Logo` at
06700390 and `Title` at 06700394-067003B7. 06004E7D (`text_clear_task_exit`), 060055E9
(`test_mode_wait`) and 06005AF1 (`test_mode_exit`): `mode_init_task`'s address in their literal
pools. 0609501D and 06095025: `CAPCOM_Logo`'s and `Title`'s addresses in the literal pool of
`Loop_Demo`.
**Recorded:** 2026-11-15 20:30:41

Tags: `play-start` `utility`

**Mechanism:** The 3rd Strike version of EarthBound "Skip the logos and the title screen" and Super
Metroid "New games skip the opening cinematic". The attract loop in `Loop_Demo` (`src/Game_Main.c`)
runs `CAPCOM_Logo` (`src/demo00.c`: the warning, CAPCOM and other logo screens), then `Title`
(`src/demo01.c`: the opening movie), then demo fights and rankings. Both are hooks:

- The new `CAPCOM_Logo` returns 1 ("done") at once, so the logo screens never show.
- The new `Title` lets the original set up the screen and the colours, then skips the
  `TT_DEMO` step (`opening_demo_tick`) by moving to `TT_HOLD` with a 1-frame timer, so it goes
  straight to the usual wipe into the demo fight.

Before that, the start-up task `mode_init_task` (`src/mode_init.c`) shows two screens of its own.
The first is the title screen: `boot_title_str` (STREET FIGHTER III, 3rd STRIKE, 990512, the
program's date) and `boot_region_str` (the region, here JAPAN) in `data/Com_Pl_tbl.c`, for up to
166 frames. The second is the region's legal warning (`warning_mes[Country - 1]`) for up to 100
frames. A button cuts either one short. Also a hook (added 2026-11-17): `mode_init_task` is
renamed `mode_init_task_orig`, and the new `mode_init_task` is a copy of it without the two
`tilemap_print_string` screens and their wait loops. It still runs everything else the same
way and in the same order: `display_mode_setup`, `cd_ready_flag`/`no_cd_flag`, `load_char_gfx`,
`setup_kage_cells`, and the 6- and 16-frame `task_sleep`s (now on a blank screen). Then it
starts the frame and entry tasks as before.

**Evidence:** `CAPCOM_Logo` and `Title` are only called from `Loop_Demo`. `mode_init_task`
is only used by address: `boot_task` (`src/boot_task.c`) starts it at power-on, and the test
menu restarts it (`src/test_mode.c`) and kills it by address (`kill_tasks_by_func`). All of
these now get the new one. The parental advisory screen is `Logo_Warning`, inside
`CAPCOM_Logo`, and was already skipped. A coin already leaves the attract loop
from any step (`Ck_Coin` at the top of `Loop_Demo`), and the title after a coin is a different routine
(`Title_At_a_Dash`), which is not changed. `sf3_cheat.py` found no moved code or data.
`git apply --check` against main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-17): works.
- The attract mode becomes demo fights and rankings only. The opening movie after a coin (in
  `Title_At_a_Dash`) still plays.
- The CPS3 BIOS screens before the game starts are not part of this program and still show.
- Start-up still takes about 1.5 seconds of blank screen (the 60-frame wait before the screens, and
  the 6- and 16-frame waits kept for safety).
- Leaving the test menu also skips the two boot screens.
- The logo screens also cleared the screen and loaded backgrounds. If leftovers from a ranking screen
  show during the next demo fight, this is why.

## Hold Start + LP + LK in the attract mode for the debug menu

**Source diff:** `patches/debug-menu.diff`
**BPS:** `sf3_ggpatch/debug-menu/` (simm1.0-.3)
**Changes:** 146 bytes. The new `Loop_Demo` at 06700000. 06194159: its address in the constant copy of
`Main_Jmp_Tbl` (the nearest symbol is `grade_t_table`).
**Recorded:** 2026-11-15 20:32:31

Tags: `demo-ready` `play-start` `video-ready` `curated`

**Mechanism:** The game still has the developers' "OBJECT TEST" debug menu (`src/CMD_MAIN.c`): BG
SELECT, OBJECT LOOK, OBJECT EDIT, OBJECT EDIT 2, HIT, ALL CHARACTER, PARTS, and pages named after staff
(YOKOYAMA, NAKAI, YOSHIZUMI, YU, RAOH, INE, OHYA). Its top routine `debug_scene_outer_dispatch` is never
called. It reads the inputs itself, runs the menu (`Debug_R_No`: set-up, graphics, players, the
menu, then the chosen page), and returns 1 when P2 holds LP + MP + HP + LK:

```c
if ((dbg_p2sw_0 & (BUTTON_PUNCHES | BUTTON_LK)) == (BUTTON_PUNCHES | BUTTON_LK)) {
    return 1;
}
```

This is a hook on `Loop_Demo` (`src/Game_Main.c`), the attract loop that the game frame task runs
while no game is on. When P1 holds Start + LP + LK, the new `Loop_Demo` clears the menu's state (as
`test_menu_init` in `src/test_mode.c` still does) and sets `Debug_w[0]` to 0x5A. While it is 0x5A, it
runs `debug_scene_outer_dispatch` each frame instead of the attract mode. When that returns 1, it clears
the flag and restarts the attract loop (`G1_DEMO_INIT`). Otherwise it runs the original.

**Evidence:** `debug_scene_outer_dispatch` is in the ROM (060A4748 in `functions.tsv`), with
`debug_main_dispatch` and the staff pages (`debug_play07` and on, `src/end_sub_3.c`). The menu's own
set-up sets `G_No0` to 0, so it must run from `Loop_Demo`, which `bg0001` calls through
`Main_Jmp_Tbl` while `G_No0` is 0. That is also where the game frame task flips the sprites. `Debug_w`
(`src/Manage.c`, 02017004) is never read or written by the game. `sf3_cheat.py` found no moved code or
data. `git apply --check` against main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-17): works.
- In the menu, P1 moves the cursor (up and down) and LP picks. The pages use both controllers, and some
  read the DIP switches.
- The source has no notes on how each page is used. Some may be unfinished or crash.
- Leaving with P2 LP + MP + HP + LK restarts the attract loop. If graphics are left over, reset the
  game.
- The `DEBUG_DISP`, `DEBUG_EDIT` and `DEBUG_SLOW` code in the source was compiled out of the arcade
  ROM (they are constant 0s), so it can't be turned on without moving code.
- A coin (or Start on free play) while holding Start + LP + LK opens the menu instead of starting a game.
- Can't be built together with other cheats that add to the end of `src/Game_Main.c`.

## No music

**Source diff:** `patches/no-music.diff`
**BPS:** `sf3_ggpatch/no-music/` (simm1.0-.3)
**Changes:** 38 bytes. The new `sound_driver_tick` at 06700000. 060007ED: its address in the vertical
blank interrupt's literal pool (`src/intr.src`; the nearest symbol is `frt_overflow_intr`).
**Recorded:** 2026-11-15 20:33:44

Tags: `demo-ready` `play-start` `utility`

**Mechanism:** The 3rd Strike version of the "No music" cheats in Metroid, SMB3, ALTTP, Super Metroid,
OoT, FF2 and EarthBound. `sound_seq_start` (`src/textsound_2.c`) starts a music sequence (header byte
0) on the 16 `bgm_voice`s and sets bit 2 of `bgm_state`. Sound effects and voices use the separate
`se_voice`s. `bgm_stop` stops the music:

```c
for (i = 0; i < 16; i++) {
    bgm_voice[i].status = 192;
}
bgm_state = 1;
```

This is a hook: the new `sound_driver_tick` (run from the vertical blank interrupt) calls `bgm_stop`
whenever music is on, then runs the original. A song is stopped on the first tick after it starts,
before any of its notes play.

**Evidence:** `sound_driver_tick` is only called from `src/intr.src`. The game never waits for the
music to end: `bgm_state` is only read by the sound driver and by the sound test
(`sound_status_read`). `sf3_cheat.py` found no moved code or data. `git apply --check` against
main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-17): works.
- Music in the test mode's sound test is silent too.
- A short jingle that is a music sequence (not a sound effect) is silent too.
- Can't be built together with "Every sound effect is the next one in the list" (both add to the end of
  `src/textsound_2.c`).
- Can't be built together with "All music plays 1.5 times as fast" (the end of `src/textsound_2.c`).

## Music and sound effects high-pitched

**Source diff:** `patches/music-and-sound-effects-high-pitched.diff`
**BPS:** `sf3_ggpatch/music-and-sound-effects-high-pitched/` (simm1.0-.3)
**Changes:** 67 bytes. The new `voice_process_secondary` at 06700000. 0613A6A5: its address in the
literal pool of `sound_driver_tick`.
**Recorded:** 2026-11-15 20:34:47

Tags: `demo-ready` `curated` `play-start` `video-ready`

**Mechanism:** The 3rd Strike version of the FF2, ALTTP and SMW "2 whole tones higher" cheats. At the end
of `voice_process_secondary` (`src/sound_voice_2.c`), each voice's pitch register is set from its
pitch (3072 units an octave, 256 a semitone):

```c
*(u16*)&regs->pitch = (u16)sound_note_to_pitch(
    (s16)((u32)voice->pitch_lfo >> 16) + voice->current_pitch + ...
```

`sound_note_to_pitch` is only called from this file, so hooking it would move code. Instead this is a
hook on `voice_process_secondary`: the new one adds 1024 (4 semitones) to `current_pitch`,
`target_pitch` and `decoded_pitch`, runs the original, then takes the 1024 off again. Inside the
original these three are only copied to each other, compared, or moved by a slide step, so the offset
changes nothing but the pitch written.

**Evidence:** `voice_process_secondary` is only called from `sound_driver_tick` (`src/textsound_2.c`),
for the 16 music voices and the 16 effect voices. Field types (all `s32`) from `include/structs.h`.
`sf3_cheat.py` found no moved code or data. `git apply --check` against main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-17): works.
- The CPS3 plays samples, so higher pitch also means faster: voices and effects are shorter and sound
  like chipmunks.
- The pitch register is 16 bits. A note already near the top may wrap around and play very low.
- The test mode's sound test is changed too.

## Every sound effect is the next one in the list

**Source diff:** `patches/next-sound-effect.diff`
**BPS:** `sf3_ggpatch/next-sound-effect/` (simm1.0-.3)
**Changes:** 269 bytes. The new code at 06700000 (`cheat_se_header`, `cheat_next_se`, `sound_request`,
`sound_request_pan`). 24 literal-pool addresses in the callers (`Se_Shock`, `Se_Myself`, `Se_Let`,
`Call_Se`, `Loop_Demo`, `Game_Manage_4th`, the sound test and others), 3 bytes each.
**Recorded:** 2026-11-15 20:36:22

Tags: `demo-ready` `play-start` `video-ready`

**Mechanism:** The 3rd Strike version of the FF2, ALTTP and OoT "Every sound effect is the next one"
cheats. Every sound goes through `sound_request` (menus and `Sound_SE`) or `sound_request_pan` (fight
sounds and voices, from the `Se_` handlers in `src/se_3.c`). Both pass a code to `sound_seq_start`
(`src/textsound_2.c`), whose first sequence byte says what it is: 0 is music, 1-0x7F a sound effect
with that priority, 0x80 and up a control sequence:

```c
hdr = *p++;
if (!hdr) {
    bgm_stop();
```

This is a hook on both: the new versions play code + 1 when both the code and the next one are sound
effects (header 1-0x7F), and the original code otherwise. So no sound effect starts a song, and music
and control codes are not changed.

**Evidence:** Neither function is called from its own file (`sound_seq_start` is, so it is not
hooked). Codes wrap at `snd_seq_max` as in `sound_seq_start`. Each character's voices
are in their own block of 0x20 codes between 0x140 and 0x3FF (Ken 0x180, Chun-Li 0x1A0, Ryu
0x200 and so on, from the `se` values in `data/*_char.c`). Each block has 18-32 sound effects
in the sequence table (`snd_seq_rom_data`, 0678F000), so code + 1 is usually that character's
next voice line. Shared hit and swing sounds are at 0x100-0x13F (62). Player 2's copies of all
of these are 0x300 codes higher (`uid * 0x300` in `src/se_3.c`). `sf3_cheat.py` found no moved
code or data. `git apply --check` against main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-17): works.
- A fighter's voice lines often become the next voice line (a different move's shout).
- The test mode's sound test plays the next effect too.
- Can't be built together with "No music" (both add to the end of `src/textsound_2.c`).
- Can't be built together with "All music plays 1.5 times as fast" (the end of `src/textsound_2.c`).

## All music plays 1.5 times as fast

**Source diff:** `patches/music-plays-faster.diff`
**BPS:** `sf3_ggpatch/music-plays-faster/` (simm1.0-.3)
**Changes:** 28 bytes. The new `sound_driver_tick` at 06700000. 060007ED: its address in the vertical
blank interrupt's literal pool (`src/intr.src`).
**Recorded:** 2026-11-15 20:37:06

Tags: `demo-ready` `play-start`

**Mechanism:** The 3rd Strike version of SMB1 "All music plays at hurry-up speed". Each tick,
`voice_process_secondary` (`src/sound_voice_2.c`) counts a music voice's note and event timers down
by the song's tick step plus an extra tempo value:

```c
voice->event_ticks -= bgm_tick_step + bgm_tempo_add;
```

`bgm_tempo_add` is only set by `bgm_tempo_set` (`src/textsound_2.c`), which the game never calls, and
`sound_seq_start` clears it. This is a hook: the new `sound_driver_tick` sets `bgm_tempo_add` to half
of `bgm_tick_step` (the song's own tempo, set by its tempo events), then runs the original. Music then
plays at 1.5 times its tempo.

**Evidence:** `sound_driver_tick` is only called from `src/intr.src`. Sound effects use
`se_tick_step` and are not changed. `sf3_cheat.py` found no moved code or data. `git apply --check`
against main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-17): works.
- Only the tempo changes, not the pitch.
- Can't be built together with "No music" or "Every sound effect is the next one in the list" (the
  same hook, or the end of the same file).

## Urien's super art II is his unused Resurrection move

**Source diff:** `patches/urien-sa2-resurrection.diff`
**BPS:** `sf3_ggpatch/urien-sa2-resurrection/` (simm1.1-.3)
**Changes:** 10 bytes, in place: 065ED39E (entry 5 of `pl13_exatt_table`) and 8 bytes of Urien's
SA II row in `asstbl_sa_ground` (065F1831-065F184B).
**Recorded:** 2026-11-15 20:50:39

Tags: `demo-ready` `curated` `play-start` `video-ready`

**Mechanism:** Gill's Resurrection is `Att_RESURRECTION` (`src/PLPAT00.c`), with animation 53. Urien
was built from Gill, and the ROM still has his copy: `Att_RESURRECTION2` (`src/PLPAT13.c`), its
refill table `glap_table2` (`data/plpat13_tbl.c`), and an animation 53 ("not started by a command",
`urien_saca_053`) with the same cues (26, 24, 22) as Gill's. Nothing starts them:

```c
case RESURRECTION2_CUE:
    char_move(&wk->wu);
    if (wk->wu.cg_type) {
        wk->wu.direction = get_life_add_point2(wk->wu.cg_type, wk->wu.direction);
    ...
    wk->wu.vital_new += wk->wu.direction;
    if (wk->wu.vital_new < wk->wu.vitality) {
        return;
```

(cue 26 refills 4 points a frame, 24 three and 22 two, until the bar is full). This cheat puts the
move on Urien's SA II, Temporal Thunder (236236+P), two in-place changes: entry 5 of
`pl13_exatt_table` (attack routine 21, `URIEN_TEMPORAL_THUNDER`) points to `Att_RESURRECTION2`, and
Urien's SA II row of `asstbl_sa_ground` (read by `execute_super_arts`, `src/PLS03.c`) starts
animation 53 instead of 66-69, the same row values as Gill's `{ 0, 53, 0 }`.

**Evidence:** `Att_RESURRECTION2` (0612AAE8 in `functions.tsv`) is not referenced. Routine 21 is
only Temporal Thunder for Urien (`cmd_data.c`). The other SA rows and table entries are unchanged.
`sf3_cheat.py` found no moved code or data. `git apply --check` against main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-18): works.
- Only when Urien picks SA II. He loses Temporal Thunder. The super still uses a gauge stock.
- Gill's resurrection runs automatically on a KO through his rebirth gauge. This one is started by
  hand, while Urien is alive, so the refill works like a heal. With a full health bar the move ends
  at once (a small hop to the ground).
- Gill's glow effect (`EFFJ7.c`) checks for Gill only, so Urien may not glow.
- A CPU Urien with SA II uses it too.

## Restore unused air parry (knocks you backwards)

**Source diff:** `patches/old-air-parry.diff`
**BPS:** `sf3_ggpatch/old-air-parry/` (simm1.2 and .3 only)
**Changes:** 4 bytes, in place: 065EBBBE and 065EBBC2, entries 34 and 35 of `plpnm_lv_00`.
**Recorded:** 2026-11-15 20:51:16

Tags: `demo-ready` `play-start` `curated` `video-ready`

**Mechanism:** A parry in the air sets the fighter's state to 34 or 35 (`defense_sky`,
`src/HITCHECK.c`), and both run `Normal_35000` (`src/PLNORMAL.c`) from the state table
`plpnm_lv_00` (`data/PLPNM_tbl.c`). The ROM also has `Normal_air_paring`, which nothing uses. It is
the same except for how it changes the fighter's speed. The used one only turns a fall into a small
rise:

```c
void remake_mvxy_PoSB(WORK* wk) {          /* Normal_35000 */
    if (wk->mvxy.a[1].sp < 0) {
        wk->mvxy.a[1].sp = wk->mvxy.a[1].sp * 30 / 100;
        wk->mvxy.a[1].sp = -wk->mvxy.a[1].sp;
    }
}
```

The old one (`setup_air_paring_mvxy`, `src/PLS02.c`) cuts the forward speed to 60% and the up or down
speed to 40%, then turns forward motion around so the fighter always moves backward, at least 2
pixels a frame. This is an in-place change: entries 34 and 35 point to `Normal_air_paring`.

**Evidence:** `Normal_air_paring` is in the ROM (06121F52 in `functions.tsv`) and is not
referenced. `plpnm_lv_00` is the only use of `Normal_35000`. Both routines read `guard_kind` the
same way and use the same animation (27). Only the low half of each pointer changed, so only chips
simm1.2 and .3 change. `sf3_cheat.py` found no moved code or data. `git apply --check` against
main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-18): works.
- A fighter who parries while falling keeps falling (40% as fast) instead of popping up, so there
  is less time to attack back in the air.
- For both players and the CPU. Ground parries are not changed.
- Uses no cheat code space.

## Each fighter's movement moves the other fighter

**Source diff:** `patches/fighters-move-each-other.diff`
**BPS:** `sf3_ggpatch/fighters-move-each-other/` (simm1.0-.3)
**Changes:** 178 bytes. 06700000-067000AF: the new `Player_move`. 06117989, 06117AB9: its address in the
literal pools of `move_P1_move_P2` and `move_P2_move_P1` (3 bytes each).
**Recorded:** 2026-11-15 21:57:44

Tags: `interesting` `demo-ready` `play-start` `video-ready`

**Mechanism:** Each frame `move_player_work` (`src/plcntset_2.c`) runs `Player_move` (`src/PLMAIN.c`)
for each fighter. That runs the fighter's input and current move, which change its own position
`wu.xyz[0].disp.pos` (X) and `wu.xyz[1].disp.pos` (height).

This is a hook: `Player_move` is renamed `Player_move_orig`, and the new `Player_move` in the CHEAT
section runs it, then:

- **X:** the fighter's change in X this frame is undone and added to the other fighter's X.
- **Height:** this can't be done with changes per frame. A jump checks its own height to land, so if
  its height were undone each frame, it would land at the top of the jump and the other fighter would
  stay in the air. So each fighter keeps its "own" height in `pt_free` (20 unused bytes at the end of
  `PLW`, `include/structs.h`, used nowhere in the code). Its move runs at that height, and the other
  fighter is put at that height. So when player 1 jumps, player 2 goes up and comes down along the same
  arc, and player 1 stays where player 2's own height is.

```c
x = wk->wu.xyz[0].disp.pos;
y = wk->wu.xyz[1].disp.pos;
wk->wu.xyz[1].disp.pos = *own_y;
Player_move_orig(wk, lv_data);
em->wu.xyz[0].disp.pos += wk->wu.xyz[0].disp.pos - x;
*own_y = wk->wu.xyz[1].disp.pos;
em->wu.xyz[1].disp.pos = *own_y;
wk->wu.xyz[0].disp.pos = x;
wk->wu.xyz[1].disp.pos = y;
```

While either fighter is throwing or being thrown (`tsukami_f`, `tsukamare_f`), nothing is swapped and
each fighter's own height is set to its real height, because the thrower places the thrown fighter
itself.

**Evidence:** `Player_move` is only called from `move_P1_move_P2` and `move_P2_move_P1`
(`src/plcntset_2.c`), for `plw[0]` and `plw[1]`. `Player_move_orig` already saves `old_pos` before the
move, as before. `pt_free` follows the `s16 reserv_add_y`, so it is 2-byte aligned. `pli_0000` clears
both `PLW`s at the start of each round, so the own heights start at 0 (the floor). The screen-edge
check (`set_field_hosei_flag`) and the push between fighters still run on the positions you see.
`sf3_cheat.py` found no moved code or data. `git apply --check` against main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-15): works.
- Screen X, not "forward": pushing right on player 1's side moves player 2 right. Walking toward the
  opponent moves the opponent the same way, so it walks away from you.
- Everything a fighter's own move does moves the other one: dashes, the forward motion of attacks,
  knockback and knock-downs. A fighter who gets hit sends the attacker flying back.
- Your own move still runs where you appear to stand, so hits, throws and facing use where you appear.
  The height your own move thinks it is at is not the one shown, so a jumping fighter's air attacks
  come out at the other fighter's height.
- A fighter can end up off the ground (standing in the air) or float for a moment after a throw ends,
  when the swapped heights jump to new values.
- Also runs in the round intro and win poses. The bonus stages use `Player_move_bonus` and are not
  changed.
- Can't be built together with "The floor is a conveyor belt", which hooks `Player_move` too.

## Ibuki's light Hien does her unused hop jump and medium Hien her bound jump

**Source diff:** `patches/ibuki-bound-and-hop-jumps.diff`
**BPS:** `sf3_ggpatch/ibuki-bound-and-hop-jumps/` (simm1.0-.3)
**Changes:** 716 bytes. 06700000-06700927: the four new animation scripts (`cheat_bound_jump`,
`cheat_bound_land`, `cheat_hop_jump`, `cheat_hop_land`). 22 bytes outside: `p7_cmd_30` (Hien's
routine numbers for LK and MK), `ibuki_saca` entries 74, 75, 77 and 78, `pl07_exatt_table` entries
11 and 12, and Ibuki's Hien row in `asstbl_sa_ground`.
**Recorded:** 2026-11-15 22:16:59

Tags: `demo-ready` `play-start`

**Mechanism:** `Att_PL07_BOUND_JUMP` and `Att_PL07_HOP_JUMP` (`src/PLPAT07.c`) are in the ROM but
not in Ibuki's move table, and no animation was made for them. They step on animation cues:

```c
case BOUND_JUMP_CUE:                    /* cue 1: take off with jump row r_no */
    char_move(&wk->wu);
    if (wk->wu.cg_type == 1) {
        setup_mvxy_data(&wk->wu, wk->wu.mvxy.index);
...
case BOUND_JUMP_MOVE:                   /* after landing and cue 10 */
    ...
    case 20: setup_mvxy_data(&wk->wu, 97);   /* bounce up */
    case 30: setup_mvxy_data(&wk->wu, 98);   /* float down */
```

The bound jump: a hop (cue 1), cue 8 in the air, land, cue 10, then a high bounce with Ibuki's jump
rows 97 (16 pixels a frame up, slowing to a stop at the top) and 98 (slow fall), and land again. The
hop jump: a hop (cue 1); on landing it waits for cue 1 again and hops with the next row; cue 8 in
the air makes the next landing the last.

None of Ibuki's animations sends cues 1, 8 or 10. A donor animation can't be used as it is: Hien's
(`ibuki_saca_028`, the best fit, with cue 20 at takeoff and cue 30 in the air) moves her itself with
`CM_MVIX` commands and lands into a lever-branch script, so the routines would only replay Hien.
So the cheat adds four new animation scripts in the CHEAT section of `data/ibuki_char.c`, made from
her own frames: the jump crouch (`ibuki_nmca_012`), the front jump (`ibuki_nmca_014`) and the
landing (`ibuki_exca_038`), with the cues where the routines wait for them. Each starts with a copy
of Hien's header. A `CM_RJA` at the start of each script picks the next landing animation:

- `cheat_bound_jump` (saca 74): crouch, take off with cue 1, cue 8 two frames later. Lands into 75.
- `cheat_bound_land` (saca 75): land with cue 10, crouch, cue 20 (bounce), cue 30 18 frames later
  (at the top), so she hangs and floats down. Lands into the normal landing (exca 38), which ends
  the move.
- `cheat_hop_jump` (saca 77): crouch, take off with cue 1, no cue 8. Lands into 78.
- `cheat_hop_land` (saca 78): land, crouch, take off with cue 1, cue 8 on the next frame. Lands into
  exca 38.

The routines go into the empty slots 11 and 12 of `pl07_exatt_table` (routines 27 and 28, were
`Att_DUMMY`). Hien's command (`p7_cmd_30`, 421+K) now starts routine 28 with LK and 27 with MK
(HK and EX are unchanged). Its rows in `asstbl_sa_ground` give them the new animations and their
first jump rows: LK `{ 124, 77, 0 }` (rows 124
then 125: a small hop, then a longer one), MK `{ 76, 74, 0 }` (row 76: Hien LK's own hop). All in place; the routines themselves are not changed.

**Evidence:** cue lists of all of Ibuki's `saca` scripts (from `data/ibuki_char.c`): only 20, 21,
30, 31, 40, 64, 88 and 255. `saca` slots 74 and 75 (scripts that only return) and 77 and 78 (copies of 76)
are not started by any table, script (`CM_JSR`/`CM_JMP`/`CM_RJA` with 5, 74-78) or code.
`jumping_union_process` (`src/PLS01.c`) lands by setting `routine_no[3]` and starting the
`CM_RJA` animation (`char_move_cmja`). `exca_038` ends with cue 255, which is how Hien's own landing
ends. `cal_mvxy_speed` mode 1 stops a speed at 0, so row 97 stops at the top of the bounce after 16
frames. The new scripts are at 8-byte-aligned addresses (the game reads them as 32-bit words).
`sf3_cheat.py` found no moved code or data. `git apply --check` against main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-15): works (LK hop jump, MK bound jump).
- Light and medium Hien are gone; HK and EX Hien still work. The CPU's Ibuki gets the new moves too
  when it picks light or medium Hien.
- Neither jump attacks: no attack boxes, as the routines have no attack step. Hurt boxes are the ones
  from her normal jump frames.
- The animation is made up from her jump and landing frames, not art made for these moves. The
  timing (frame lengths, where the cues fall) is a guess.
- The bounce hangs at the top for a moment and then falls slowly (row 98 only has a small
  gravity), so the bound jump is long and easy to punish.
- If the first bound-jump hop lands before cue 8 (it shouldn't: cue 8 comes 2 frames after takeoff),
  the routine waits for cue 1 in the landing script, which has none, and the move ends after it.

## Ibuki's Kazekiri flies forward instead of up (farther with stronger kicks)

**Source diff:** `patches/kazekiri-flies-forward.diff`
**BPS:** `sf3_ggpatch/kazekiri-flies-forward/` (simm1.0-.3)
**Changes:** 47 bytes, all in `ibuki_movexy_table` rows 43-50 (06463028-06463085).
**Recorded:** 2026-11-15 22:43:32

Tags: `demo-ready` `curated` `play-start`

**Mechanism:** Kazekiri (623+K) is `Att_SHOURYUUKEN` (`src/PLPATUNI.c`). Its row in
`asstbl_sa_ground` gives each strength a rising row (`r_no`: 43 LK, 44 MK, 45 HK, 46 EX) and a
falling row (`data_ix`: 47-50):

```c
case 20:    /* takeoff */
    setup_mvxy_data(&wk->wu, wk->wu.mvxy.index);        /* rows 43-46 */
...
case 30:    /* top of the kick */
    setup_mvxy_data(&wk->wu, wk->as->data_ix);           /* rows 47-50, then fall until landing */
```

The rising rows were a fast climb (y speed 2048-3168, gravity -256) with a small forward drift
(416-480, slowing down). The cheat changes the 8 rows in place (`data/ibuki_move.c`):

| Row | Was (x spd, x acc, mode, y spd, y acc, mode) | Now |
| --- | --- | --- |
| 43 LK rise | 416, -8, 1, 2048, -256, 1 | 1024, 0, 1, 1024, -128, 1 |
| 44 MK rise | 416, -16, 1, 2624, -256, 1 | 1536, 0, 1, 1024, -128, 1 |
| 45 HK rise | 480, -20, 1, 3168, -256, 1 | 2048, 0, 1, 1024, -128, 1 |
| 46 EX rise | 480, -20, 1, 3168, -256, 0 | 2560, 0, 1, 1024, -128, 1 |
| 47 LK fall | 128, -6, 1, 0, -128, 0 | 1024, 0, 1, 0, -128, 0 |
| 48 MK fall | 128, -6, 1, 0, -112, 0 | 1536, 0, 1, 0, -128, 0 |
| 49 HK fall | 128, -6, 1, 0, -112, 0 | 2048, 0, 1, 0, -128, 0 |
| 50 EX fall | 288, -6, 1, 0, -120, 0 | 2560, 0, 1, 0, -128, 0 |

Every strength now rises only about 18 pixels (8 frames, then the y speed stops at 0 because of
mode 1), flies flat until cue 30, and drops for about 9 frames. The forward speed stays the same the
whole time: 4, 6, 8 and 10 pixels a frame. With about 19-20 frames in the air that is about 75, 115,
160 and 200 pixels (the original went about 20-30 pixels forward).

**Evidence:** rows 43-50 are only named by Ibuki's Kazekiri row in `asstbl_sa_ground` (`{ 43, 24, 47 }`
... `{ 46, 27, 50 }`), no other Ibuki row in `data/asstbl.c`, and no `CM_MVIX` in
`data/ibuki_char.c`. Cue 20 to cue 30 is 10 frames for LK and MK (`ibuki_saca_024`, `025`) and 11
for HK and EX (`026`, `027`). `sf3_cheat.py` found no moved code or data. `git apply --check`
against main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-15): works.
- The animation and hit boxes are still the uppercut's: an upward kick that now travels sideways. It
  hits less high, so it is a worse anti-air.
- The flight distances are worked out from the rows, not measured.
- The EX version's follow-up after a hit (`CM_HJMP` in `ibuki_saca_027`) is not changed.
- The CPU's Ibuki uses the new Kazekiri too.

## Ground special moves work in the air

**Source diff:** `patches/ground-specials-in-the-air.diff`
**BPS:** `sf3_ggpatch/ground-specials-in-the-air/` (simm1.0-.3)
**Changes:** 386 bytes. 326 in the cheat area (new `check_special_attack`, `Player_attack` and
`process_attack`). 60 outside, all literal-pool addresses of those three functions: the callers in
`src/PLS00.c` (`nm_02000` ... `check_cg_cancel_data`), `plmain_lv_02` and `process_ndcca`.
**Recorded:** 2026-11-15 23:37:47

Tags: `demo-ready` `play-start` `curated` `video-ready`

**Mechanism:** `check_special_attack` (`src/PLS03.c`) checks only the air specials (slots 46-55)
when the fighter is above the ground:

```c
} else if (wk->wu.xyz[1].disp.pos > 0) {
    goto air;
}
```

Two more things keep a ground special on the ground. Each special's first step calls
`hoken_muriyari_chakuchi` (`src/PLPAT.c`), which sets the height to 0. And `process_attack`
(`src/PLS00.c`) only ends a move on its end cue (255, or 64) at height 0:

```c
if (wk->wu.xyz[1].disp.pos == 0 || wk->bs2_on_car != 0) {
    jumping_cg_type_check(wk);
```

The cheat hooks all three (renamed to `_orig`, new versions in the CHEAT section):

- `check_special_attack`: in the air, the original runs first (air specials still win). If nothing
  matched, it runs again with the height set to 0, so the ground specials are checked, and the
  height is put back. When a ground special starts, it sets `pt_free[4]` (an unused byte of the
  player work).
- `Player_attack`: when `pt_free[4]` is set, it clears it and puts the height back after the
  move's first step, so the forced landing does nothing. (The check and the first step run in the
  same frame.)
- `process_attack`: after the original, if the move has reached its end cue in the air, the
  fighter falls 8 pixels a frame. At height 0 the original ends the move as usual.

It still respects the "no air specials" flag (`spmv_ng_flag` 0x20000000) and the "no ground
specials" flag (0x10000000), and leaves the bonus-stage car alone.

**Evidence:** `check_special_attack` is called only from `src/PLS00.c` (literal pools).
`Player_attack` and `process_attack` are only called through `plmain_lv_02` and
`process_ndcca`. In `player_mv_4000` (`src/PLMAIN.c`), `check_lever_data` (the input checks)
runs before `plmain_lv_02` (`Player_attack`) in the same frame. `hoken_muriyari_chakuchi` is
called from the first step of the specials (`PLPATxx.c`, `plpatNN.c`, `PLPATUNI.c`) and the
command normals in `src/PLPAT.c`. No source uses `pt_free`. `sf3_cheat.py` found no moved code
or data. `git apply --check` against main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-19): works.
- Only special moves, not super arts. Supers use their own checks (`check_super_arts_attack`) and
  are not changed.
- Most ground specials don't move the fighter up or down, so the fighter hangs in the air for the
  whole move (a fireball thrown in mid-jump) and then drops straight down at 8 pixels a frame, with
  no landing animation. Moves that jump on their own (uppercuts like Shoryuken, which use
  `jumping_union_process`) take off from the height they started at and land normally.
- Moves with their own ground checks, throws (command grabs) and moves that dash along the ground
  may look wrong or end early. Command grabs in the air were not checked.
- A move whose animation ends with neither cue 255 nor 64 would hang until its script runs out.
- The CPU can use it too, when its inputs match in the air.
- No conflict with "Each fighter's movement moves the other fighter": that cheat uses `pt_free`
  bytes 0-1, and this one uses byte 4. They can be built together with `--name`.

## Special moves travel twice as far sideways

**Source diff:** `patches/specials-travel-twice-as-far.diff`
**BPS:** `sf3_ggpatch/specials-travel-twice-as-far/` (simm1.0-.3)
**Changes:** 228 bytes. 06700000-067000E7: the new `Player_attack`. 065EAF95: its entry in the
`routine_no[1]` jump table `plmain_lv_02` (`data/PLMAIN_tbl.c`).
**Recorded:** 2026-11-16 01:14:56

Tags: `demo-ready` `play-start` `video-ready`

**Mechanism:** Every special move and super art runs through `Player_attack` (`src/PLPAT.c`), which
calls the fighter's own move routine (`plxx_extra_attack_table`, `routine_no[2]` 16 and up). The
routine moves the fighter with `char_move` (animation steps, `cg_add_xy`) and the `mvxy` speeds
(`add_mvxy_speed`), all inside that call. This is a hook: the new `Player_attack` notes the
fighter's x position (`xyz[0].cal`, 16.16), runs the original, and adds the sideways movement of
that frame a second time. Each frame moves twice as far, and the move lasts as long as before, so it
is twice as fast and goes twice as far. Height is not changed.

Only special moves: `check_special_attack` (`src/PLS03.c`) points `wk->as` at rows 8-17 of
`asstbl_sa_ground` or `asstbl_sa_air` (command slots 28-37 and 46-55). Super arts use rows 0-7
(`check_super_arts_attack`), leap attacks use `asstbl_lv_D010`, and command normals use routines
below 16, so none of them change.

**Evidence:** `Player_attack` is only called through `plmain_lv_02`. It isn't run during hit stop
(`check_hit_stop` in `player_mv_4000`, `src/PLMAIN.c`). The screen-edge and push checks in
`move_player_work` (`src/plcntset_2.c`) run after, so walls still stop a fighter. Not while throwing
or being thrown (`tsukami_f`, `tsukamare_f`; the thrown fighter is placed from the thrower), and not
in bonus stages. `sf3_cheat.py` found no moved code or data. `git apply --check` against main:
applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-16): works.
- Moves that don't travel (most fireballs, Shoryuken's mostly upward path) change little. The
  projectiles themselves are not changed (see "Projectiles fly twice as fast").
- A move's hit boxes don't change, so a fast-moving move may pass the opponent between its active
  frames and miss, or cross through them.
- Moves that place the fighter at a set spot (teleports, follow-ups that move to the opponent) also
  go twice as far from where they started, which may put them past the target.
- Both fighters, player or CPU.
- Can't be built together with "Ground special moves work in the air", which also hooks
  `Player_attack`, without merging the diffs by hand.

## Special moves travel 1.5 times as far sideways

**Source diff:** `patches/specials-travel-1-5x-as-far.diff`
**BPS:** `sf3_ggpatch/specials-travel-1-5x-as-far/` (simm1.0-.3)
**Changes:** 235 bytes. 06700000-067000EF: the new `Player_attack`. 065EAF95: its entry in the
`routine_no[1]` jump table `plmain_lv_02` (`data/PLMAIN_tbl.c`).
**Recorded:** 2026-11-16 01:17:18

Tags: `demo-ready` `curated` `play-start` `video-ready`

**Mechanism:** The same hook as "Special moves travel twice as far sideways", with half the extra
movement. The new `Player_attack` (`src/PLPAT.c`) notes the fighter's x position (`xyz[0].cal`,
16.16), runs the original, and adds half of that frame's sideways movement again:

```c
wk->wu.xyz[0].cal += (wk->wu.xyz[0].cal - x0) / 2;
```

The move lasts as long as before, so it is 1.5 times as fast and goes 1.5 times as far. Only special
moves (`wk->as` in rows 8-17 of `asstbl_sa_ground` or `asstbl_sa_air`), not super arts, command
normals or leap attacks. Height is not changed.

**Evidence:** As for the twice-as-far version: `Player_attack` is only called through
`plmain_lv_02`, not during hit stop; walls and pushing are checked after it in `move_player_work`.
Not while throwing or being thrown, and not in bonus stages. The division rounds toward 0, so a
leftward move gets the same extra as a rightward one. `sf3_cheat.py` found no moved code or data.
`git apply --check` against main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-16): works.
- Moves that don't travel (most fireballs) change little. Projectiles are not changed.
- Fast moves may pass the opponent between their active frames, less often than at 2 times.
- Teleports and follow-ups that move to the opponent go 1.5 times as far from where they started.
- Both fighters, player or CPU.
- Can't be built together with "Special moves travel twice as far sideways" or "Ground special moves
  work in the air" (all three hook `Player_attack`) without merging the diffs by hand.

## Blocked special moves do full damage

**Source diff:** `patches/blocked-specials-full-damage.diff`
**BPS:** `sf3_ggpatch/blocked-specials-full-damage/` (simm1.1 and simm1.3 only; the other two chips
are not changed)
**Changes:** 3 bytes. 0618A9CB, 0618A9CD, 0618A9CF: `kezuri_pow_table` entries 1-3 (in place).
**Recorded:** 2026-11-17 20:18:11

Tags: `demo-ready` `play-start`

**Mechanism:** When a hit is blocked, `check_dm_att_guard` (`src/HITCHECK.c`) divides its damage by
the attack's chip divisor (`kezuri_pow`):

```c
ds->dm_vital = ds->dm_vital / as->kezuri_pow;
if (ds->dm_vital == 0) ds->dm_vital = 1;
```

`set_new_attnum` (`src/CHARMOVE.c`) picks the divisor from `kezuri_pow_table`
(`data/CHARSET_tbl.c`) with the 2-bit `kez` column of the attack's row in `data/<name>_attr.c`:
`{ 0, 4, 8, 16 }`, where 0 means no chip damage. The cheat changes the table in place to
`{ 0, 1, 1, 1 }`, so a blocked attack that did 1/4, 1/8 or 1/16 damage now does all of it. Attacks
with `kez` 0 (all normal attacks and throws) still do none.

**Evidence:** Of the attack rows in all `data/*_attr.c` files, 912 have `kez` 1-3 (149, 315 and 448).
Every one that a script uses belongs to a special move, an EX move or a super art. Fireballs use the
same check. `kezuri_pow_table` is read only in `set_new_attnum` and in `setup_metamor_kezuri`
(Twelve's X.C.O.P.Y., entry 3). `sf3_cheat.py` found no moved code or data. `git apply --check`
against main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-18): works.
- Super arts too: their attack rows use the same table, so blocked supers do full damage as well.
- The damage is the full hit's damage after the usual multipliers (difficulty, power-ups, combo
  scaling). The blocker still blocks: block stun, no knockdown, no stun gauge.
- If the damage is more than the blocker's health left, the block becomes a hit and KOs them (the
  game's chip KO), as before. Moves marked `no_death_attack` leave them at 0 health instead.
- Parried hits still do no damage.
- Both fighters, player or CPU.

## Every character speaks with another character's voice

**Source diff:** `patches/voices-from-another-character.diff`
**BPS:** `sf3_ggpatch/voices-from-another-character/` (simm1.0-.3)
**Changes:** 331 bytes. The new code at 06700000-06700113 (`cheat_voice_header`,
`cheat_other_voice`, `sound_request`, `sound_request_pan`). 24 literal-pool addresses in the callers
(`Se_Shock`, `Se_Myself`, `Se_Let`, `Call_Se`, `Check_Finish_SE`, `Loop_Demo`, `Game_Manage_4th`, the
sound test and others), 3 bytes each.
**Recorded:** 2026-11-17 23:38:31

Tags: `demo-ready` `curated` `play-start` `video-ready`

**Mechanism:** Built like "Every sound effect is the next one in the list". Every sound goes through
`sound_request` or `sound_request_pan` (`src/textsound_2.c`), and both are hooks. Each character's
voice lines are in their own block of 0x20 sound codes between 0x160 and 0x3DF. The `se` values in
`data/*_char.c` show this: Ken 0x180, Chun-Li 0x1A0, Ryu 0x200, Remy 0x220, Elena 0x2A0, Akuma
0x2C0, Q 0x300, Necro 0x320, Hugo 0x340, Dudley 0x380, and so on. Player 2's copies are 0x300
higher (`uid * 0x300` in `src/se_3.c`). The new `cheat_other_voice` moves a code in 0x160-0x3DF
(or 0x460-0x6DF for player 2) to the same place in the next block, so 0x3C0-0x3DF wraps to
0x160. It does this only when both codes are sound effects: the first sequence byte is 1-0x7F, the
same check `sound_seq_start` makes. Otherwise the original code plays. So Ken's lines come out in
Chun-Li's voice, Chun-Li's in the voice of the character after her, Ryu's in Remy's, and so on.

**Evidence:** The layout comes from `snd_seq_rom_data` (0678F000) in the reference program, which
has 18-32 sound effects in each block, and from the `se` values in the character scripts.
`Check_Voice_SE` (the alternate voice setting, `Voice_SE_Data` in `data/SE_tbl2.c`) maps codes
inside 0x140-0x3FF, before the hook runs, so it still works. The shared voice and hit sounds at
0x100-0x15F, and the codes from 0x3E0 up (bonus stage, announcer and system sounds), are not
changed. `sf3_cheat.py` found no moved code or data. `git apply --check` against main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-17): works.
- The blocks don't line up exactly with characters. Some characters use two blocks (Yang, Makoto,
  Oro), and a few blocks hold lines of two characters, so a character can speak in two other
  voices.
- Each character's lines are not in the same order, so a line usually comes out as a different
  shout (a special's name, a grunt or a win line) in the other voice.
- Where the next block has no sound at that place, the original line plays.
- The test mode's sound test also plays the moved code.
- Can't be built together with "Every sound effect is the next one in the list", "No music" or "All
  music plays 1.5 times as fast" (all add to the end of `src/textsound_2.c`).

## Slow-motion sound in hit stop

**Source diff:** `patches/slow-motion-sound-in-hit-stop.diff`
**BPS:** `sf3_ggpatch/slow-motion-sound-in-hit-stop/` (simm1.0-.3)
**Changes:** 255 bytes. The new `voice_process_secondary` at 06700000-06700103. 0613A6A5: its
address in the literal pool of `sound_driver_tick`.
**Recorded:** 2026-11-17 23:56:52

Tags: `interesting` `demo-ready` `play-start` `video-ready`

**Mechanism:** On a hit, the game freezes both fighters for a few frames (hit stop): the attacker's
`hit_stop` and the defender's `dm_stop`, counted down by `check_hit_stop` (`src/PLMAIN.c`). A
KO starts a 95-frame slow motion (`set_conclusion_slow`, `src/SLOWF.c`): `SLOW_flag` is 3 (the
game runs every 4th frame) for most of it, then 2 and 1 (`slow_timer_to_flag`). This is a hook on
`voice_process_secondary` (`src/sound_voice_2.c`), which writes each sound voice's pitch register
once a frame. For sound effect voices only, it lowers the pitch by:

- half a semitone (128) for each frame of hit stop left on either fighter (the larger of
  `hit_stop` and `dm_stop`, either sign, at most 16 frames: 8 semitones), so a heavy hit's
  sound starts deep and slides back up as the freeze runs out; or
- during the KO slow motion, 4 semitones (1024) for each step of `SLOW_flag` (an octave at
  1/4 speed), if that is more. The sound's sequence also runs at the game's speed then:
  `se_tick_step` is divided by `SLOW_flag + 1` for the call.

The pitches and `se_tick_step` are put back after the original runs, the same way as "Music and
sound effects high-pitched". The hit sound itself starts in the frame after the hit, when the hit
stop is already set.

**Evidence:** `voice_process_secondary` is only called from `sound_driver_tick` (vblank).
`plw`, `SLOW_flag` and `se_tick_step` are globals (`include/work.h`). `se_tick_step` is only
set by the sequence's tempo command in `voice_process_primary` and used in
`voice_process_secondary`. `sf3_cheat.py` found no moved code or data. `git apply --check`
against main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-18): works.
- The music is not changed.
- Every sound effect playing at the time is lowered, not just the hit's: voices and other sounds
  too. Blocks and parries have hit stop too, so they are lowered as well.
- If the game is paused during hit stop, sounds stay low until it goes on.
- Can't be built together with "Music and sound effects high-pitched" (both hook
  `voice_process_secondary`).

## Special moves go 25% less high

**Source diff:** `patches/specials-move-25-less-vertically.diff`
**BPS:** `sf3_ggpatch/specials-move-25-less-vertically/` (simm1.0-.3)
**Changes:** 245 bytes. 06700000-067000FB: the new `Player_attack`. 065EAF95: its entry in the
`routine_no[1]` jump table `plmain_lv_02` (`data/PLMAIN_tbl.c`).
**Recorded:** 2026-11-18 00:04:45

Tags: `demo-ready` `play-start`

**Mechanism:** The same hook as "Special moves travel 1.5 times as far sideways", for height. The
new `Player_attack` (`src/PLPAT.c`) notes the fighter's height (`xyz[1].cal`, 16.16), runs the
original, and takes a quarter of that frame's up or down movement off again:

```c
wk->wu.xyz[1].cal -= (wk->wu.xyz[1].cal - y0) / 4;
```

Since the move's routine moves the fighter by its speed each frame, the whole path is 3/4 as high,
and the fighter comes back down on the same frame as before. It is skipped when the original put
the fighter at or below the ground, so a landing still lands at height 0. Only special moves
(`wk->as` in rows 8-17 of `asstbl_sa_ground` or `asstbl_sa_air`), not super arts, command
normals, jumps or leap attacks. Sideways movement is not changed.

**Evidence:** As for the sideways versions: `Player_attack` is only called through
`plmain_lv_02`, not during hit stop. Not while throwing or being thrown, and not in bonus stages.
The division rounds toward 0, so rising and falling get the same cut. `sf3_cheat.py` found no
moved code or data. `git apply --check` against main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-18): works.
- Rising specials (Ken's and Ryu's Shoryuken, Chun-Li's Spinning Bird Kick and the like) peak 25%
  lower. Their hit boxes move with the fighter, so some may miss high opponents they used to hit.
- A special done in the air that only goes down (a dive kick) comes down 25% slower, so it lasts
  longer before it lands.
- A move that sets the height to a fixed value instead of moving by a speed is cut by a quarter of
  the jump, then goes back to normal on the next frame.
- Projectiles are not changed. Both fighters, player or CPU.
- Can't be built together with "Special moves travel twice as far sideways", "Special moves travel
  1.5 times as far sideways" or "Ground special moves work in the air" (all hook `Player_attack`)
  without merging the diffs by hand.

## Jumps are 25% lower

**Source diff:** `patches/jumps-25-lower.diff`
**BPS:** `sf3_ggpatch/jumps-25-lower/` (simm1.0-.3)
**Changes:** 231 bytes. 06700000-067000C7: `cheat_lower_jump` and the new `Normal_18000`,
`Normal_18000_init_unit` and `Normal_53000`. Outside: their slots in the normal routine table
`plpnm_lv_00` (065EBB7D-065EBB9D for states 18-26, 065EBC09 for state 53), and
`Normal_18000_init_unit`'s address in the literal pools of `Attack_03000` (06126535) and
`hoken_muriyari_chakuchi` (06126E4D), 3 bytes each.
**Recorded:** 2026-11-18 00:07:48

Tags: `demo-ready` `play-start`

**Mechanism:** A jump takes off in `Normal_18000` (`src/PLNORMAL.c`, states 18-26: the
neutral, forward and back jumps and high jumps), which loads the jump's speeds from `jpdat_tbl`:

```c
setup_mvxy_data(&wk->wu, jpdat_tbl[wk->wu.routine_no[2] - 18][1]);
add_mvxy_speed(&wk->wu);
```

`mvxy.a[1]` is the upward speed and `mvxy.d[1]` the gravity added to it each frame (16.16).
`Normal_18000_init_unit` does the same for a jump out of an attack (`src/PLPAT.c`), and
`Normal_53000` for the jump that follows it. Hooks on all three call `cheat_lower_jump` right
after takeoff, which cuts both the upward speed and the gravity to 3/4 and takes back a quarter of
the takeoff frame's rise. The arc is then 3/4 as high, but the jump lasts as many frames and goes
as far sideways. Jump attacks keep using the jump's speeds, so they follow the lower arc.

**Evidence:** `Normal_18000` and `Normal_53000` are only called through `plpnm_lv_00`;
`Normal_18000_init_unit` only from `src/PLPAT.c`. `jumping_union_process` lands the fighter
when the height reaches 0, so landing is not changed. `sf3_cheat.py` found no moved code or data.
`git apply --check` against main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-18): works.
- Both fighters, player or CPU.
- Ibuki's wall jump (`Normal_52000`, `remake_sankaku_tobi_mvxy`) is not hooked. It keeps the
  lower gravity of the jump before it; when it sets a fresh upward speed it goes about 1/3 higher
  than the normal wall jump, and when it builds on the current upward speed it stays about 3/4 as
  high.
- Special moves that jump use their own speeds and are not changed (see "Special moves go 25% less
  high"). Neither are dashes, hops, Ibuki's bound or knockdowns.
- Anti-airs and air attacks were spaced for full-height jumps, so some may now hit or miss
  differently.

## Special moves go 50% less high

**Source diff:** `patches/specials-move-50-less-vertically.diff`
**BPS:** `sf3_ggpatch/specials-move-50-less-vertically/` (simm1.0-.3)
**Changes:** 243 bytes. 06700000-067000F7: the new `Player_attack`. 065EAF95: its entry in the
`routine_no[1]` jump table `plmain_lv_02` (`data/PLMAIN_tbl.c`).
**Recorded:** 2026-11-18 00:07:48

Tags: `demo-ready` `play-start` `video-ready`

**Mechanism:** The same hook as "Special moves go 25% less high", with a bigger cut. The new
`Player_attack` (`src/PLPAT.c`) notes the fighter's height (`xyz[1].cal`, 16.16), runs the
original, and keeps half of that frame's up or down movement off again:

```c
wk->wu.xyz[1].cal -= (wk->wu.xyz[1].cal - y0) / 2;
```

The whole path is 1/2 as high, and the fighter comes back down on the same frame as before. It is
skipped when the original put the fighter at or below the ground, so a landing still lands at
height 0. Only special moves (`wk->as` in rows 8-17 of `asstbl_sa_ground` or `asstbl_sa_air`),
not super arts, command normals, jumps or leap attacks. Sideways movement is not changed.

**Evidence:** As for the 25% version. `sf3_cheat.py` found no moved code or data.
`git apply --check` against main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-18): works.
- Rising specials (Shoryuken, Spinning Bird Kick and the like) peak 50% lower, so they miss high
  opponents more often than in the 25% version.
- A special done in the air that only goes down (a dive kick) comes down 50% slower, so it lasts
  much longer before it lands.
- A move that sets the height to a fixed value instead of moving by a speed is cut for one frame,
  then goes back to normal on the next.
- Projectiles are not changed. Both fighters, player or CPU.
- Can't be built together with the other "Special moves go ... less high" versions, the two
  "Special moves travel ... sideways" cheats or "Ground special moves work in the air" (all hook
  `Player_attack`) without merging the diffs by hand.

## Special moves go 75% less high

**Source diff:** `patches/specials-move-75-less-vertically.diff`
**BPS:** `sf3_ggpatch/specials-move-75-less-vertically/` (simm1.0-.3)
**Changes:** 239 bytes. 06700000-067000F3: the new `Player_attack`. 065EAF95: its entry in the
`routine_no[1]` jump table `plmain_lv_02` (`data/PLMAIN_tbl.c`).
**Recorded:** 2026-11-18 00:07:48

Tags: `demo-ready` `play-start` `video-ready` `curated`

**Mechanism:** The same hook as "Special moves go 25% less high", with a bigger cut. The new
`Player_attack` (`src/PLPAT.c`) notes the fighter's height (`xyz[1].cal`, 16.16), runs the
original, and keeps only a quarter of that frame's up or down movement:

```c
wk->wu.xyz[1].cal = y0 + (wk->wu.xyz[1].cal - y0) / 4;
```

The whole path is 1/4 as high, and the fighter comes back down on the same frame as before. It is
skipped when the original put the fighter at or below the ground, so a landing still lands at
height 0. Only special moves (`wk->as` in rows 8-17 of `asstbl_sa_ground` or `asstbl_sa_air`),
not super arts, command normals, jumps or leap attacks. Sideways movement is not changed.

**Evidence:** As for the 25% version. `sf3_cheat.py` found no moved code or data.
`git apply --check` against main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-18): works.
- Rising specials (Shoryuken, Spinning Bird Kick and the like) peak 75% lower, so they miss high
  opponents more often than in the 25% version.
- A special done in the air that only goes down (a dive kick) comes down 75% slower, so it lasts
  much longer before it lands.
- A move that sets the height to a fixed value instead of moving by a speed is cut for one frame,
  then goes back to normal on the next.
- Projectiles are not changed. Both fighters, player or CPU.
- Can't be built together with the other "Special moves go ... less high" versions, the two
  "Special moves travel ... sideways" cheats or "Ground special moves work in the air" (all hook
  `Player_attack`) without merging the diffs by hand.

## Jumps are 50% lower

**Source diff:** `patches/jumps-50-lower.diff`
**BPS:** `sf3_ggpatch/jumps-50-lower/` (simm1.0-.3)
**Changes:** 219 bytes. 06700000-067000BF: `cheat_lower_jump` and the new `Normal_18000`,
`Normal_18000_init_unit` and `Normal_53000`. Outside: their slots in `plpnm_lv_00`
(065EBB7D-065EBB9D, 065EBC09) and `Normal_18000_init_unit`'s address in the literal pools of
`Attack_03000` (06126535) and `hoken_muriyari_chakuchi` (06126E4D), 3 bytes each.
**Recorded:** 2026-11-18 00:08:59

Tags: `demo-ready` `play-start` `video-ready` `curated`

**Mechanism:** The same hooks as "Jumps are 25% lower", with a bigger cut. At takeoff,
`cheat_lower_jump` halves the upward speed (`mvxy.a[1]`) and the gravity (`mvxy.d[1]`), and
takes back half of the takeoff frame's rise. The arc is half as high, but the jump lasts as many
frames and goes as far sideways. Jump attacks follow the lower arc.

**Evidence:** As for the 25% version. `sf3_cheat.py` found no moved code or data.
`git apply --check` against main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-18): works.
- Both fighters, player or CPU.
- Ibuki's wall jump is not hooked. It keeps the halved gravity of the jump before it; when it sets a
  fresh upward speed it goes about twice as high as the normal wall jump, and when it builds on the
  current upward speed it stays about half as high.
- Special moves that jump, dashes, hops, Ibuki's bound and knockdowns are not changed.
- Air attacks have half the height to come out in, so some may land before they hit.
- Can't be built together with "Jumps are 25% lower" (same hooks).

## No chip damage from blocked special moves

**Source diff:** `patches/no-chip-damage.diff`
**BPS:** `sf3_ggpatch/no-chip-damage/` (simm1.1 and simm1.3 only)
**Changes:** 3 bytes. 0618A9CB, 0618A9CD, 0618A9CF: entries 1-3 of `kezuri_pow_table` (in place).
**Recorded:** 2026-11-18 00:09:48

Tags: `demo-ready` `play-start` `curated`

**Mechanism:** The opposite of "Blocked special moves do full damage". When a hit is blocked,
`check_dm_att_guard` (`src/HITCHECK.c`) does chip damage only if the attack has a chip divisor:

```c
if (as->kezuri_pow) {
    ...
    ds->dm_vital = ds->dm_vital / as->kezuri_pow;
    ...
} else {
    ds->dm_vital = 0;
}
```

`set_new_attnum` (`src/CHARMOVE.c`) picks the divisor from `kezuri_pow_table`
(`data/CHARSET_tbl.c`), `{ 0, 4, 8, 16 }`. The cheat changes it in place to `{ 0, 0, 0, 0 }`, so
every blocked attack takes the `else` path and does no damage. In place.

**Evidence:** As for the full-damage cheat: every attack row with a nonzero chip column belongs to a
special move, an EX move or a super art, and fireballs use the same check (and the one in
`check_dm_att_blocking` for projectiles is also skipped when `kezuri_pow` is 0).
`setup_metamor_kezuri` (Twelve's X.C.O.P.Y.) reads entry 3, now 0 too. `sf3_cheat.py` found no
moved code or data. `git apply --check` against main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-18): works.
- Super arts too: they use the same table, so blocked supers do no damage either, and a block can't
  KO (no chip KO).
- The hit spark effect (`effect_02`, `src/EFF02.c`) also reads `kezuri_pow` to choose the chip
  spark, so blocked specials show the normal block spark and sound instead.
- Both fighters, player or CPU.
- Can't be built together with "Blocked special moves do full damage" (same table).

## Special moves are 25% faster

**Source diff:** `patches/specials-25-faster.diff`
**BPS:** `sf3_ggpatch/specials-25-faster/` (simm1.0-.3)
**Changes:** 293 bytes. 06700000-0670012F: `cheat_in_special` and the new `Player_attack`.
065EAF95: its entry in the `routine_no[1]` jump table `plmain_lv_02` (`data/PLMAIN_tbl.c`).
**Recorded:** 2026-11-18 00:30:16

Tags: `demo-ready` `play-start`

**Mechanism:** `Player_attack` (`src/PLPAT.c`) runs a fighter's attack for one frame: it steps the
move's animation script and moves the fighter. The new `Player_attack` runs the original, and on
every 4th frame of a special move runs it a second time, so the move's animation, movement and
timing (startup, active frames and recovery) all go 25% faster. The count is kept in
`pt_free[12]` (unused by the game) and starts again with each move. A frame counts as a special
move when `wk->as` is in rows 8-17 of `asstbl_sa_ground` or `asstbl_sa_air`, as in "Special
moves travel twice as far sideways". The second run is skipped if the first one ended the special
or started a new move, or if the fighter is in hit stop.

**Evidence:** `Player_attack` is only called through `plmain_lv_02`, and not during hit stop.
`pt_free` is not used anywhere in the original source. Hit checks run once a frame after all
fighters move, so they see the fighter after both runs. `sf3_cheat.py` found no moved code or
data. `git apply --check` against main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-18): works.
- Only special and EX moves, for both fighters, player or CPU. Super arts, normals, command throws
  (while holding or held) and projectiles already flying are not changed. A fireball still comes
  out of the faster animation, so it comes out sooner.
- On a doubled frame the hit check only sees the second step. A move whose hit box is out for
  only 1 frame can skip it and miss.
- Anything a move does once a frame (cancel windows, timers, sounds started by the script) runs at
  the faster rate too.
- Uses `pt_free[12]`. Can't be built together with the other cheats that hook `Player_attack`
  ("Special moves are ... faster", "Special moves travel ... sideways", "Special moves go ... less
  high", "Ground special moves work in the air") without merging the diffs by hand.

## Special moves are 50% faster

**Source diff:** `patches/specials-50-faster.diff`
**BPS:** `sf3_ggpatch/specials-50-faster/` (simm1.0-.3)
**Changes:** 293 bytes. 06700000-0670012F: `cheat_in_special` and the new `Player_attack`.
065EAF95: its entry in the `routine_no[1]` jump table `plmain_lv_02` (`data/PLMAIN_tbl.c`).
**Recorded:** 2026-11-18 00:30:16

Tags: `demo-ready` `play-start` `curated` `video-ready`

**Mechanism:** `Player_attack` (`src/PLPAT.c`) runs a fighter's attack for one frame: it steps the
move's animation script and moves the fighter. The new `Player_attack` runs the original, and on
every 2nd frame of a special move runs it a second time, so the move's animation, movement and
timing (startup, active frames and recovery) all go 50% faster. The count is kept in
`pt_free[12]` (unused by the game) and starts again with each move. A frame counts as a special
move when `wk->as` is in rows 8-17 of `asstbl_sa_ground` or `asstbl_sa_air`, as in "Special
moves travel twice as far sideways". The second run is skipped if the first one ended the special
or started a new move, or if the fighter is in hit stop.

**Evidence:** `Player_attack` is only called through `plmain_lv_02`, and not during hit stop.
`pt_free` is not used anywhere in the original source. Hit checks run once a frame after all
fighters move, so they see the fighter after both runs. `sf3_cheat.py` found no moved code or
data. `git apply --check` against main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-18): works.
- Only special and EX moves, for both fighters, player or CPU. Super arts, normals, command throws
  (while holding or held) and projectiles already flying are not changed. A fireball still comes
  out of the faster animation, so it comes out sooner.
- On a doubled frame the hit check only sees the second step. A move whose hit box is out for
  only 1 frame can skip it and miss, which is more likely here than at 25%.
- Anything a move does once a frame (cancel windows, timers, sounds started by the script) runs at
  the faster rate too.
- Uses `pt_free[12]`. Can't be built together with the other cheats that hook `Player_attack`
  ("Special moves are ... faster", "Special moves travel ... sideways", "Special moves go ... less
  high", "Ground special moves work in the air") without merging the diffs by hand.

## Special moves swap their sideways and up-down movement

**Source diff:** `patches/specials-swap-x-and-y.diff`
**BPS:** `sf3_ggpatch/specials-swap-x-and-y/` (simm1.0-.3)
**Changes:** 797 bytes. 06700000-06700333: `cheat_in_special`, `cheat_get32`, `cheat_put32`,
`cheat_fall` and the new `Player_attack`. 065EAF95: its entry in the `routine_no[1]` jump table `plmain_lv_02`
(`data/PLMAIN_tbl.c`).
**Recorded:** 2026-11-18 15:30:35

Tags: `demo-ready` `interesting` `play-start`

**Mechanism:** A hook on `Player_attack` (`src/PLPAT.c`), which runs a fighter's attack for one
frame. During a special move, forward movement becomes upward, backward becomes downward (stopping
at the ground), upward becomes forward and downward becomes backward. A Shoryuken flies forward and
comes back; a Hurricane Kick or a dashing punch rises into the air.

Swapping each frame's movement alone would break the moves, since they check their own height (a
Shoryuken would land on its first falling frame). So the move runs on its own, unswapped position:

- Kept per fighter: the move's distance from its start, forward and up (16.16, in
  `pt_free[12-15]` and `pt_free[16-19]`), the start height (`pt_free[0-3]`), and whether a
  special is running (`pt_free[4]`). They start again at 0 on a move's first frame
  (`routine_no[3] == RN3_START`).
- Before the original runs, the fighter is put at the move's own position: the start plus the
  unswapped distance. The start's sideways position is worked out from where the fighter is shown,
  so walls and pushing from the frame before still count.
- After it runs, the new distance is saved, and the fighter is shown at the start plus the swapped
  distance (height at least 0).
- Recovery: while the move's own position is on the ground and doesn't move (most often its
  recovery, which can be long, as with Ibuki), a fighter shown above the ground drops with gravity
  while the move goes on: 0.375 pixels a frame faster each frame, at most 9 pixels a frame. The
  frames of dropping are counted in `pt_free[5]`, and the total drop is kept in `pt_free[6-7]`
  (1/16 pixels). If the move moves again, the drop stays and the count starts again. Once the
  fighter reaches the ground, the game ends the move as usual.
- The game ends a move whose animation is over (`cg_type` 0xFF) only when the fighter is at height
  0: `process_attack` (`src/PLS00.c`) calls `jumping_cg_type_check`, which goes back to standing,
  only `if (wk->wu.xyz[1].disp.pos == 0 ...)`. So when the animation is over and the fighter is
  above the ground (or the special has ended some other way into `PLAYER_NORMAL` there),
  `cheat_fall` puts them in the falling part of a neutral jump: `routine_no[2]` 22 (`Normal_18000`,
  `src/PLNORMAL.c`), `routine_no[3]` 1 (`N18_AIR`), the neutral jump's animation and gravity
  (`jpdat_tbl[4]`), and no speed. They drop and land through `jumping_union_process` as usual.

Forward is set by `rl_flag`, as in `add_mvxy_speed` (`src/PLS02.c`). A special move is `wk->as`
in rows 8-17 of `asstbl_sa_ground` or `asstbl_sa_air`, as in the other special-move cheats.

**Evidence:** `Player_attack` is only called through `plmain_lv_02`, not during hit stop.
`position_x`/`position_y` are set from `xyz` each frame in `src/plcntset_2.c`, after the
fighters move. `pt_free` is not used in the original source; slippery floors reads it as 16-bit
values, so it is 2-byte aligned. `sf3_cheat.py` found no moved code or data. `git apply
--check` against main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Changed on 2026-11-18 (2):** the user found that many specials stood still in the air in their
recovery pose before falling, for many frames with Ibuki. The fighter now drops during the
recovery (above) instead of waiting for the animation to end.

**Fixed on 2026-11-18:** the user found that fighters didn't land after specials: they paused in the
air for several seconds, then did the special again by themselves, higher each time. The first
build only made fighters fall once they were back in `PLAYER_NORMAL`, but the game never put a
fighter in the air back there (the height check above), so the move stayed stuck on its last frame
until its script started it again, from the new height. Now the fall starts as soon as the
animation is over.

**Caveats:**

- Tested by the user in MAME (2026-11-19): works.
- Only special and EX moves, for both fighters, player or CPU. Not super arts, normals, command
  throws (while holding or held), or projectiles once they are out.
- Ground specials that travel can leave the fighter high up when they end; they then fall from
  there in a neutral jump pose, and can be hit as in a jump. A fighter hit while floating during
  the special gets the game's usual air hit reaction.
- Moves that go backward stay on the ground (they can't go below it), so their sideways part is lost.
- A move that turns the fighter around partway (`rl_flag` changes) may jump a little that frame.
- The hit boxes follow the swapped position, so many specials will miss where they used to hit,
  and hit where they used to miss.
- If a wall stops the fighter, the move's own position doesn't know: the move still goes on in its
  own count.
- A ground special that stops moving partway and then goes on (a pause between steps) drops a
  little during the pause, and goes on from the lower height.
- The drop is not a jump: the fighter stays in the move's animation and can't block or act until
  the move's recovery would allow it on the ground.
- Uses `pt_free[0-7]` and `[12-19]`. Can't be built together with the other cheats that hook
  `Player_attack` without merging the diffs by hand.

## Special moves swap their sideways and up-down movement, with twice the sideways movement

**Source diff:** `patches/specials-swap-x-and-y-double-sideways.diff`
**BPS:** `sf3_ggpatch/specials-swap-x-and-y-double-sideways/` (simm1.0-.3)
**Changes:** 806 bytes. 06700000-0670033F: `cheat_in_special`, `cheat_get32`, `cheat_put32`,
`cheat_fall` and the new `Player_attack`. 065EAF95: its entry in the `routine_no[1]` jump table
`plmain_lv_02` (`data/PLMAIN_tbl.c`).
**Recorded:** 2026-11-19 00:31:54

Tags: `demo-ready` `video-ready` `interesting` `play-start`

**Mechanism:** The same hook as "Special moves swap their sideways and up-down movement", but a
move's rise is shown as twice as much forward movement. Only the two lines that turn the move's
upward distance into a sideways offset change: `sx = xyz[0].cal - (rl_flag ? gu * 2 : -gu * 2)`
before the original runs, and `x1 = sx + (rl_flag ? gu * 2 : -gu * 2)` after it. The move's
forward movement still becomes height at 1:1, and the recovery drop and the fall at the end are
the same.

Why: a MAME log of the first version (2026-11-19) showed the swap working, but Ryu's Shoryukens
only rise 58, 91 and 130 pixels (LP, MP, HP), and the sprite art reaches far above that point, so
most of what looks like rising was still there. The swapped height (the move's own forward drift)
was 33, 54 and 67 pixels. With this version the Shoryukens go 116, 182 and 260 pixels forward
and back.

**Evidence:** as for the first version. `sf3_cheat.py` found no moved code or data. `git apply
--check` against main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-11-19): works.
- The same caveats as the first version.
- A rising move still comes back to where it started: the rise is forward, the fall is backward.
- Near a wall, the doubled forward part stops at the wall sooner.

## Ibuki's Raida slides forward 5 times as far (farther with stronger punches)

**Source diff:** `patches/raida-slides-5x-as-far.diff`
**BPS:** `sf3_ggpatch/raida-slides-5x-as-far/` (simm1.0 and .3)
**Changes:** 6 bytes. 06463310, 06463313, 06463328, 0646332B, 06463340, 06463343:
`ibuki_movexy_table` rows 105, 107 and 109 (the speed's high byte and the slowdown's low byte of
each).
**Recorded:** 2026-12-05 16:58:29

**Mechanism:** Raida (63214+P, Ibuki's command slot 29, `p7_cmd_29` in `data/cmd_data.c`) runs
`Att_CHOUCHUURENGEKI` (`src/PLPATUNI.c`, routine 18). Its row in `asstbl_sa_ground` (`data/asstbl.c`)
gives `r_no` 105 (LP), 107 (MP) and 109 (HP and EX) as the movement row:

```c
case RN3_START:
    reset_mvxy_data(&wk->wu);
    wk->wu.mvxy.index = wk->as->r_no;
...
default:
    char_move(&wk->wu);
    cal_mvxy_speed(&wk->wu);
    add_mvxy_speed(&wk->wu);
    switch (wk->wu.cg_type) {
    case 20: setup_mvxy_data(&wk->wu, wk->wu.mvxy.index); wk->wu.mvxy.index++; ...
    case 21: reset_mvxy_data(&wk->wu); ...
```

The animations (`ibuki_saca_032`-`034` in `data/ibuki_char.c`) have one `cg_type` 20 mark on
their first line and a 21 mark on their fifth, so the move slides for 18 (LP), 22 (MP) or 26 (HP)
frames using only rows 105/107/109. Rows 106/108/110 (the pull-back) are never reached. The rows
were speed 640/704/768 (1/256 pixel a frame) with a slowdown of 40 a frame in mode 0 (no stop at
zero): about 18, 21 and 23 pixels. In place, both the speed and the slowdown are now 5 times as
large (3200/3520/3840 and -200). Since the distance is the sum of speed minus slowdown per frame,
this makes it exactly 5 times as far for the same frames: about 91, 105 and 116 pixels, still
increasing from LP to HP.

**Evidence:** `ibuki_movexy_table` rows 105-110 read from `data/ibuki_move.c`; no other Ibuki row
in `data/asstbl.c` uses 105, 107 or 109 as `r_no` or `data_ix` (107-110 appear only as animation
numbers), and `src/PLPAT07.c` sets no fixed row in this range. Each row is 12 bytes, so row 105 is
`ibuki_movexy_table+4EC`, as `sf3_cheat.py` printed. `sf3_cheat.py` found no moved code or data.
`git apply --check` against main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Not tested.
- The grab's active frames come after about 4-7 frames of sliding, so it also reaches farther
  (roughly 45 pixels farther for LP).
- As before, the speed goes slightly below zero in the last frames, so she drifts back a little
  at the end, now 5 times as much.
- Walls and the other fighter's body still stop or push her.
- No ROM built (ask for one).

## Skip the high-score screens in the attract mode

**Source diff:** `patches/skip-high-scores.diff`
**BPS:** `sf3_ggpatch/skip-high-scores/` (simm1.0-.3)
**Changes:** 76 bytes. The new `Ranking` at 06700000-06700047. 06095151 and 06096BED: `Ranking`'s
address in the literal pools of `Loop_Demo` and `Disp_Ranking`.
**Recorded:** 2026-12-05 17:01:32

**Mechanism:** The attract loop `Loop_Demo` (`src/Game_Main.c`) shows a high-score screen after
each demo fight (`G1_DEMO_RANKING` and `G1_DEMO_RANKING2`, `if (Ranking()) Loop_Demo_Sub();`).
`Ranking` (`src/RANKING.c`) runs `Ranking_01` there (`D_No0` 0), whose steps are draw (1st),
flash the entries in (2nd-4th) and `Ranking_01_5th`: wait `D_Timer`, then set up the next demo
fight (`Setup_Demo_PL`, `Setup_Demo_Arts`, `Setup_Demo_Stage`, `Game01_Sub` after the first
ranking), wipe the screen and return done. A hook: `Ranking` is renamed `Ranking_orig`, and the
new `Ranking` moves the attract ranking straight to its last step on its first frame:

```c
if (G_No0 == G0_DEMO && D_No0 == 0 && D_No1 == 0) {
    D_No1 = 4;      /* Ranking_01_5th */
    D_No2 = 0;      /* RK5_WAIT */
    D_Timer = 1;
}
return Ranking_orig();
```

So the next demo is still set up and the screen still wipes, but no scores are drawn and the
ranking music (`BGM_Request(7)` in `Ranking_01_1st`) doesn't start. This is the same trick as the
`Title` hook in "Skip the boot screens, the logos and the opening movie".

**Evidence:** `Ranking`'s callers: `Loop_Demo` (twice) and `Disp_Ranking` (the ranking after a
game, `G0_GAME`, with `D_No0` 1 for `Ranking_00`); the hook only acts in `G0_DEMO` with `D_No0` 0.
`G_No0`, `D_No0`-`D_No2` and `D_Timer` are globals in `include/work.h`. `sf3_cheat.py` found no
moved code or data. `git apply --check` against main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Not tested.
- A base cheat (2026-12-05): every full ROM set includes it, the BPS patches of other cheats don't.
- `Ranking_01_1st` is skipped, so its `tilemap_fill_all`, `Ranking_Sub` and `effect_58_init`
  don't run. If the text layer from the demo fight is left on screen during the wipe, that is why.
- The ranking after a game (with name entry) is not changed.

## Every fighter's special moves are other fighters' special moves (a fixed set)

**Source diff:** `patches/mixed-specials-static.diff`
**BPS:** `sf3_ggpatch/mixed-specials-static/` (simm1.0-.3)
**Changes:** 3406 bytes. 2176 in the cheat area (06700000-06700CCC: the hooks, `cheat_mix_tables`,
`cheat_mix_start`, the loadouts `cheat_mix_set_*`). 1230 outside: 410 literal-pool entries (3 bytes each)
that held the addresses of `set_char_move_init`, `Player_move` and `Player_attack`, now the hooks.
**Recorded:** 2026-12-06 02:14:01

Tags: `demo-ready` `play-start` `video-ready` `interesting`

**Mechanism:** `check_special_attack` (`src/PLS03.c`) checks the command slots 28-37 of the fighter's
`player_cmd` entry (`data/cmd_data.c`), and the super art check does the same for slots 20-27. On a
match it sets
`wk->as = &asstbl_sa_ground[pn][i - 20][j].as` (`j` is the strength, 3 = EX) and calls
`hissatsu_setup_union(wk, wk->cp->waza_r[i][j])`, which puts the fighter in `PLAYER_ATTACK`
(`routine_no[1]` 4) with the move's routine in `routine_no[2]`. `Player_attack` (`src/PLPAT.c`) then runs
`plxx_extra_attack_table[wk->player_number](wk)` for `routine_no[2]` 16 and up, and that routine plays
animations from the fighter's own tables (set by `set_char_base_data` from `char_init_data[charset_id]`).

The cheat gives each ground super art and special input a donor move from another character: a table
of `{donor, slot, rno[4]}` per character for slots 20-37 (`cheat_mix_set`, `cheat_mix_pick`). Hooks:

- `Player_attack` (renamed `Player_attack_orig`, the copy is the same apart from two lines): on the
  first frame of a special or super art (`RN3_START`), `cheat_mix_start` finds the slot from `wk->as`
  (rows 0-17 of `asstbl_sa_ground`), borrows the
  donor's tables with `cheat_mix_tables(&wk->wu, plid_data[donor])` (all of `set_char_base_data`'s tables
  except the fighter's own colours, priority, sprite group and Z position), points `wk->as` at the donor's
  `asstbl_sa_ground` row and sets `routine_no[2]` to the donor's routine. `pt_free[1]` (1 = borrowed) and
  `pt_free[2]` (the donor) hold the state; the game never uses `pt_free`. The dispatch is
  `plxx_extra_attack_table[wk->pt_free[1] ? wk->pt_free[2] : wk->player_number](wk)`.
- `Player_move` (`src/PLMAIN.c`) and `set_char_move_init` (`src/CHARMOVE.c`, K&R like the original):
  `cheat_mix_restore` gives the fighter's own tables back once it leaves `PLAYER_ATTACK`, and restarts an
  animation still running from the donor's tables from the fighter's own table.
- Counter moves (Dudley's Cross Counter, `CM_ATMF` sets `atemi_flag` 1): a caught hit first puts the
  fighter in `PLAYER_DAMAGE`, then `damage_atemi_setup` (`src/PLPDM.c`) jumps back to the attack routine.
  The tables stay borrowed in `PLAYER_DAMAGE` while `atemi_flag` is 1 or 2.
- Hit-grabs (Ibuki's Raida, for example): when the hit connects, `HITCHECK.c` moves the fighter to
  `PLAYER_CATCH` (`routine_no[1]` 2) with the borrowed `cmcr`/`cmcf` data, and the victim to
  `PLAYER_CAUGHT`. The tables stay borrowed in `PLAYER_CATCH` too (fixed 2026-12-06: before that,
  the tables went back to the fighter's own at the grab and the game could lock up).

Projectiles work as they are: `effect_13_init` takes its data from the donor's script.

The loadouts (input → move):

- Gill: Meteor Strike → Sean SA I Hadou Burst; Seraphic Wing → Urien SA II Temporal Thunder; Cyber Lariat →
  Ryu Tatsumaki Senpukyaku; Moonsault Knee Drop → Twelve A.X.E.; Pyrokinesis → Gouki Gou Hadoken; Psycho
  Headbutt → Ken Shoryuken.
- Alex: SA I Hyper Bomb → Urien SA I Tyrant Slaughter; SA II Boomerang Raid → Gouki SA II Messatsu Gou Shoryu;
  SA III Stun Gun Headbutt → Chun-Li SA III Tensei Ranka; Air Knee Smash → Ryu Shoryuken; Power Bomb → Dudley
  Ducking; Flash Chop → Twelve N.D.L.; Air Stampede → Ken Tatsumaki Senpukyaku; Slash Elbow → Necro Tornado
  Hook; Spiral DDT → Sean Zenten (roll).
- Ryu: SA I Shinkuu Hadoken → Makoto SA II Abare Tosanami; SA III Denjin Hadoken → Q SA I Critical Combo
  Attack; SA II Shin Shoryuken → Remy SA I Light of Justice; Shoryuken → Remy Rising Rage Flash; Hadoken →
  Chun-Li Kikouken; Tatsumaki Senpukyaku → Ibuki Hien; Joudan Sokutou Geri → Dudley Cross Counter.
- Yun: SA III Genei Jin → Remy SA III Blue Nocturne; SA II Sourai Rengeki → Gill Seraphic Wing; SA I You Hou →
  Ryu SA II Shin Shoryuken; Zenpou Tenshin → Elena Mallet Smash; Tetsuzan Kou → Necro Flying Viper; Kobokushi
  → Remy Light of Virtue (low); Nishoukyaku → Gouki Gou Shoryuken; Zesshou Hohou → Yang Tourou Zan.
- Dudley: SA I Rocket Uppercut → Ryu SA III Denjin Hadoken; SA II Rolling Thunder → Ibuki SA III Yami Shigure;
  SA III Corkscrew Blow → Oro SA II Yagyou Dama; Jet Upper → Yun Nishoukyaku; Punch and Cross → Ibuki Raida;
  Cross Counter → Elena Lynx Tail; Machine Gun Blow → Urien Chariot Tackle; Ducking → Sean Tackle; Short Swing
  Blow → Remy Light of Virtue (high).
- Necro: SA I Magnetic Storm → Dudley SA III Corkscrew Blow; SA III Electric Snake → Yang SA I Raishin
  Mahhaken; SA II Slam Dance → Ken SA III Shippu Jinraikyaku; Snake Fang → Yun Kobokushi; Denji Blast → Dudley
  Jet Upper; Tornado Hook → Elena Rhino Horn; Flying Viper → Oro Nichirin Shou; Rising Cobra → Makoto Oroshi.
- Hugo: SA I Gigas Breaker → Elena SA II Brave Dance; SA II Megaton Press → Sean SA II Shoryu Cannon; SA III
  Hammer Frenzy → Gouki SA I Messatsu Gou Hadou; Moonsault Press → Ibuki Kasumi Gake; Meat Squasher → Urien
  Dangerous Headbutt; Shootdown Backbreaker → Makoto Fukiage; Giant Palm Bomber → Gill Pyrokinesis; Monster
  Lariat → Q Dashing Head Attack; Ultra Throw → Chun-Li Hazan Shuu.
- Ibuki: SA III Yami Shigure → Sean SA III Hyper Tornado; SA II Yoroi Doshi → Gouki SA III Messatsu Gou Rasen;
  Kazekiri → Elena Scratch Wheel; Raida → Oro Jinchuu Watari; Hien → Ryu Joudan Sokutou Geri; Tsuiji Goe →
  Dudley Cross Counter; Tsumuji → Sean Tornado; Kubiori → Urien Metallic Sphere; Kasumi Gake → Necro Snake
  Fang.
- Elena: SA I Spinning Beat → Chun-Li SA II Houyoku Sen; SA II Brave Dance → Remy SA II Supreme Rising Rage
  Flash; SA III Healing → Ryu SA I Shinkuu Hadoken; Scratch Wheel → Yang Kaihou; Rhino Horn → Q Dashing Leg
  Attack; Mallet Smash → Ibuki Tsuiji Goe; Lynx Tail → Twelve N.D.L. (kick); Spin Scythe → Alex Slash Elbow.
- Oro: SA III Tengu Stone → Makoto SA I Seichuusen Godanzuki; SA II Yagyou Dama → Gill Meteor Strike; SA I
  Kishin Riki → Yun SA II Sourai Rengeki; SA II Yagyou Dama, two-punch version → Necro SA III Electric Snake;
  Oni Yanma → Chun-Li Spinning Bird Kick; Niou Riki → Hugo Giant Palm Bomber; Nichirin Shou → Remy Light of
  Virtue (low); Jinchuu Watari → Yang Senkyuutai.
- Yang: SA III Sei-ei Enbu → Alex SA II Boomerang Raid; SA I Raishin Mahhaken → Dudley SA I Rocket Uppercut;
  SA II Tenshin Senkyuutai → Elena SA III Healing; Zenpou Tenshin → Yun Tetsuzan Kou; Kaihou → Alex Air Knee
  Smash; Tourou Zan → Elena Spin Scythe; Senkyuutai → Sean Ryuubi Kyaku; Byakko Soushouda → Oro Nichirin Shou.
- Ken: SA I Shoryu Reppa → Necro SA I Magnetic Storm; SA II Shinryuken → Yang SA II Tenshin Senkyuutai; SA III
  Shippu Jinraikyaku → Urien SA III Aegis Reflector; Shoryuken → Elena Scratch Wheel; Hadoken → Gouki
  Shakunetsu Hadoken; Tatsumaki Senpukyaku → Makoto Hayate.
- Sean: SA I Hadou Burst → Ken SA I Shoryu Reppa; SA II Shoryu Cannon → Chun-Li SA I Kikoushou; SA III Hyper
  Tornado → Q SA II Deadly Double Combination; Sean Tackle → Remy Cold Blue Kick; Dragon Smash → Necro Denji
  Blast; Ryuubi Kyaku → Urien Violence Knee Drop; Zenten (roll) → Ryu Hadoken; Tornado → Gouki Tatsumaki
  Zankuukyaku.
- Urien: SA I Tyrant Slaughter → Twelve SA I X.N.D.L.; SA II Temporal Thunder → Alex SA III Stun Gun Headbutt;
  SA III Aegis Reflector → Yun SA I You Hou; Chariot Tackle → Ibuki Tsumuji; Violence Knee Drop → Oro Oni
  Yanma; Metallic Sphere → Chun-Li Kikouken; Dangerous Headbutt → Necro Rising Cobra.
- Gouki: SA I Messatsu Gou Hadou → Dudley SA II Rolling Thunder; SA II Messatsu Gou Shoryu → Hugo SA II
  Megaton Press; SA III Messatsu Gou Rasen → Ibuki SA II Yoroi Doshi; Gou Shoryuken → Gill Psycho Headbutt;
  Gou Hadoken → Urien Metallic Sphere; Tatsumaki Zankuukyaku → Yun Zesshou Hohou; Shakunetsu Hadoken → Dudley
  Short Swing Blow; Hyakkishuu → Alex Flash Chop.
- Chun-Li: SA I Kikoushou → Elena SA I Spinning Beat; SA II Houyoku Sen → Ken SA II Shinryuken; SA III Tensei
  Ranka → Urien SA I Tyrant Slaughter; Spinning Bird Kick → Sean Dragon Smash; Hyakuretsu Kyaku → Q High Speed
  Barrage; Kikouken → Ryu Hadoken; Hazan Shuu → Hugo Monster Lariat.
- Makoto: SA II Abare Tosanami → Yun SA II Sourai Rengeki; SA III Tanden Renki → Ibuki SA II Yoroi Doshi; SA I
  Seichuusen Godanzuki → Ken SA III Shippu Jinraikyaku; Fukiage → Ibuki Kazekiri; Oroshi → Ken Hadoken; Hayate
  → Dudley Machine Gun Blow; Karakusa → Yang Byakko Soushouda.
- Q: SA I Critical Combo Attack → Hugo SA II Megaton Press; SA II Deadly Double Combination → Elena SA III
  Healing; SA III Total Destruction → Gouki SA I Messatsu Gou Hadou; Dashing Head Attack → Gill Cyber Lariat;
  Dashing Leg Attack → Gouki Gou Shoryuken; High Speed Barrage → Twelve N.D.L.; Capture and Deadly Blow →
  Necro Rising Cobra.
- Twelve: SA I X.N.D.L. → Elena SA II Brave Dance; SA III X.C.O.P.Y. → Urien SA III Aegis Reflector; A.X.E. →
  Gill Moonsault Knee Drop; N.D.L. → Ken Hadoken; N.D.L. (kick) → Gouki Shakunetsu Hadoken.
- Remy: SA I Light of Justice → Gouki SA II Messatsu Gou Shoryu; SA III Blue Nocturne → Gill Seraphic Wing; SA
  II Supreme Rising Rage Flash → Necro SA I Magnetic Storm; Rising Rage Flash → Sean Dragon Smash; Light of
  Virtue (high) → Gill Pyrokinesis; Light of Virtue (low) → Dudley Short Swing Blow; Cold Blue Kick → Ibuki
  Hien.

Each move was picked for its job (anti-air, projectile, rush, other, super art) from the pools of
"Every fighter's special moves are random other fighters' special moves (a new set each game)", with no
donor twice for one fighter. Super arts were added on 2026-12-06 (02:27). Grew out of the prototype "Ryu does Ibuki's Hien" (not kept).

**Evidence:** `check_special_attack`, `hissatsu_setup_union` (`src/PLS03.c`), `Player_attack`
(`src/PLPAT.c`), `set_char_base_data`, `set_char_move_init` (`src/CHARMOVE.c`), `Player_move`
(`src/PLMAIN.c`), `get_damage_reaction_data` and `damage_atemi_setup` (`src/PLPDM.c`), `player_cmd`
(`data/cmd_data.c`), `asstbl_sa_ground` (`data/asstbl.c`), `plid_data`. The diff is made by a script
from `data/cmd_data.c`, so each donor routine number is the one in the donor's command entry.
`git apply --check` against main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-12-06): everything tried worked, including Gill's Pyrokinesis on
  Hugo and Remy and Dudley's Cross Counter (also when it catches a hit). Not every move was tried.
  Tested again with the super arts mixed (2026-12-06): worked well.
- Ground specials and ground super arts (slots 20-37) change. Air specials, air super arts and normal
  moves are the fighter's own. The super art gauge (its length and stocks) is the one for the super art
  the player picked, not the donor's.
- Command throws, and super arts that throw or start a lasting mode, are never given out: Alex SA I
  Hyper Bomb, Yun SA III Genei Jin, Necro SA II Slam Dance, Hugo SA I Gigas Breaker and SA III Hammer
  Frenzy, Oro SA III Tengu Stone and SA I Kishin Riki, Yang SA III Sei-ei Enbu, Makoto SA III Tanden
  Renki, Q SA III Total Destruction, Twelve SA III X.C.O.P.Y. (These inputs are still replaced.)
- The input of each move stays the fighter's own (Ryu's 236+P does Chun-Li's Kikouken).
- The donor's move plays in the fighter's colours, so it can look off (Ibuki's Hien on Ryu did).
- Gill has no EX moves: his EX rows in `asstbl_sa_ground` copy the heavy ones. An EX input on a Gill
  move spends the meter and does the heavy version (Remy, checked by the user). No soft lock.
- A projectile on an input that was not a projectile input may not have the one-on-screen limit.
- Gill is only played with a cheat that makes him selectable.
- No ROM built (ask for one). One was built on 2026-12-06 and deleted the same day.

## Every fighter's special moves are random other fighters' special moves (a new set each game)

**Source diff:** `patches/mixed-specials-random.diff`
**BPS:** `sf3_ggpatch/mixed-specials-random/` (simm1.0-.3)
**Changes:** 3891 bytes. 2658 in the cheat area (06700000-06700AE0: the hooks, `cheat_mix_tables`,
`cheat_mix_start`, `cheat_mix_pick`, the pools and `cheat_mix_roles`). 1233 outside: 411 literal-pool
entries (3 bytes each) that held the addresses of `set_char_move_init`, `Player_move`, `Player_attack`
and `Sel_PL_3rd`, now the hooks.
**Recorded:** 2026-12-06 02:14:01

Tags: `demo-ready` `play-start` `video-ready` `interesting`

**Mechanism:** The same move swap as "Every fighter's special moves are other fighters' special moves
(a fixed set)" (the `Player_attack`, `Player_move` and `set_char_move_init` hooks), with a random
`cheat_mix_pick`:

- Each ground super art and special input of each fighter (slots 20-37) has a role
  (`cheat_mix_roles[24][18]`, -1 = the fighter's own move): 0 anti-air, 1 projectile, 2 rush, 3 other,
  4 super art. The tables are anti-air (15 moves), projectile (12), rush (24, with Chun-Li's Spinning
  Bird Kick), other (26) and super art (46). Each special pool also holds the 26 "other" moves, and
  rush and other are one pool (`cheat_mix_pools`, two tables each, read by `cheat_mix_at`): anti-air
  41, projectile 38, rush or other 50, super art 46. Changed on 2026-12-06 (see Caveats).
- `cheat_mix_pick(wk, k)` runs an LCG (`x = x * 1103515245 + 12345`) from the side's seed for slots
  0 to k, takes `(x >> 16) % n` in that role's pool, and steps past donors already used (the fighter's
  own character first), so no donor comes twice (super arts and specials together).
- The seed for each side is in `unused_flag_a` and `unused_flag_b` (s8 globals the game only clears in
  `mode_init`). `Sel_PL_3rd` (`src/sel_pl.c`) is renamed `Sel_PL_3rd_orig`; the hook calls it and, when
  the player confirms a character (`SP_No[ID][0]` moves on) and `Continue_Coin[ID] == 0` (a new game, not
  a continue), sets a new seed from `random_16_com()` (never 0). A seed of 0 gets one at once.

So the moves change each new game (and after a reset), and a continue keeps them.

**Evidence:** As in the fixed-set entry, plus `Sel_PL_3rd`, `SP_No`, `Continue_Coin` (reset in
`src/continue.c`, counted up in `src/entry_2.c`), `unused_flag_a` and `unused_flag_b`. `git apply
--check` against main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-12-06): new moves after each reset, the same moves after a
  continue, no problems seen. Not every move was drawn.
- Tested again by the user in MAME with the super arts mixed (2026-12-06): works well.
- The wider pools (2026-12-06, user's request: Spinning Bird Kick moved from anti-air to rush, rush and
  other merged, "other" added to the anti-air and projectile pools): tested by the user in MAME
  (2026-12-06), works well.
- 2026-12-06: the user saw a lock-up in attract mode when Makoto did Ibuki's Raida (a hit-grab).
  The tables went back to Makoto's own when the grab started (`PLAYER_CATCH`), so the grab ran on
  Makoto's animations. Fixed in all four mixed-specials cheats (the tables now stay borrowed in
  `PLAYER_CATCH`), and the ROM sets were rebuilt. Tested by the user in MAME with this cheat
  (2026-12-06): no lock-ups.
- An anti-air or projectile input can now get an "other" move (Dudley's Ducking on a Shoryuken input,
  for example).
- The pools leave out command throws, air-only moves, and super arts that throw or start a lasting
  mode (listed in the fixed-set entry). Gouki's Ashura Senkuu (and slot 34) and Q's move for while his
  super art is active stay their own.
- The seed is one byte, so each fighter has at most 255 different loadouts.
- A role only says what kind of move it is, not the input: any 236+P can become a Shoryuken.
- Both sides draw separately, so a mirror match gets two different sets.
- The other caveats of the fixed-set entry apply (colours, Gill's EX, projectile limit).
- ROM set built (2026-12-06): `sf3_ggpatch/mixed-specials-random/sfiii3nr1.zip`, not on Batocera yet.

## Every fighter's special moves are random moves of any fighter, with no balancing (a new set each game)

**Source diff:** `patches/mixed-specials-chaos-random.diff`
**BPS:** `sf3_ggpatch/mixed-specials-chaos-random/` (simm1.0-.3)
**Changes:** 3607 bytes. 2374 in the cheat area (06700000-067009EC: the hooks, `cheat_mix_tables`,
`cheat_mix_start`, `cheat_mix_pick`, the pools and `cheat_mix_roles`). 1233 outside: 411 literal-pool
entries (3 bytes each) that held the addresses of `set_char_move_init`, `Player_move`, `Player_attack`
and `Sel_PL_3rd`, now the hooks.
**Recorded:** 2026-12-06 03:23:06

Tags: `demo-ready` `play-start` `video-ready` `interesting`

**Mechanism:** The same move swap as "Every fighter's special moves are other fighters' special moves (a
fixed set)" (the `Player_attack`, `Player_move` and `set_char_move_init` hooks), but the moves are not
picked by job and repeats are allowed. Two pools: `cheat_mix_specials` (77 ground specials)
and `cheat_mix_supers` (46 ground super arts). `cheat_mix_roles[24][18]` gives each slot 20-37 pool 0
(special), 1 (super art) or -1 (own move). `cheat_mix_pick` runs the same LCG and seed as "Every
fighter's special moves are random other fighters' special moves (a new set each game)" (new seed in the
`Sel_PL_3rd` hook for a new game, kept on a continue), and takes `(x >> 16) % n` with no check for
repeats. So any special input can get any special (an anti-air input can become a projectile or a rush),
the same donor or the same move can come more than once, and a fighter can get its own move back.

This is the imbalanced version of the random cheat above.

**Evidence:** As in the fixed-set entry, plus `Sel_PL_3rd`, `SP_No` and `Continue_Coin` (as in the
random cheat). `git apply --check` against main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Tested by the user in MAME (2026-12-06): works well.
- Hit-grabs (Ibuki's Raida, for example) could lock up the game before the fix of 2026-12-06 (see the
  random entry). The ROM set was rebuilt with the fix. Tested by the user in MAME with the fix
  (2026-12-06): no lock-ups.
- The pools leave out command throws, air-only moves, and super arts that throw or start a lasting
  mode (listed in the fixed-set entry). The inputs of those moves are still replaced. Gouki's Ashura
  Senkuu (and slot 34) and Q's move for while his super art is active stay their own.
- Some loadouts are much stronger or weaker than others, by design.
- The seed is one byte, so each fighter has at most 255 different loadouts. Both sides draw
  separately.
- The other caveats of the fixed-set entry apply (colours, Gill's EX, projectile limit, super art
  gauge).
- ROM set built (2026-12-06): `sf3_ggpatch/mixed-specials-chaos-random/sfiii3nr1.zip`, not on Batocera
  yet.

## Every fighter's special moves are moves of any fighter, with no balancing (a fixed set)

**Source diff:** `patches/mixed-specials-chaos-static.diff`
**BPS:** `sf3_ggpatch/mixed-specials-chaos-static/` (simm1.0-.3)
**Changes:** 3406 bytes. 2176 in the cheat area (06700000-06700CCC: the hooks, `cheat_mix_tables`,
`cheat_mix_start`, the loadouts `cheat_mix_set_*`). 1230 outside: 410 literal-pool entries (3 bytes each)
that held the addresses of `set_char_move_init`, `Player_move` and `Player_attack`, now the hooks.
**Recorded:** 2026-12-06 03:23:06

**Mechanism:** The same move swap as "Every fighter's special moves are other fighters' special moves (a
fixed set)" (the `Player_attack`, `Player_move` and `set_char_move_init` hooks), but the moves are not
picked by job and repeats are allowed. The loadouts are fixed tables (`cheat_mix_set_*`, as
in the fixed-set entry), drawn once from the pools of "Every fighter's special moves are random moves of
any fighter, with no balancing (a new set each game)": any special for a special input, any super art for
a super art input, repeats and the fighter's own moves allowed.

The loadouts (input → move):

- Gill: Meteor Strike → Makoto SA II Abare Tosanami; Seraphic Wing → Ryu SA I Shinkuu Hadoken; Cyber Lariat →
  Sean Tackle; Moonsault Knee Drop → Q Dashing Head Attack; Pyrokinesis → Hugo Giant Palm Bomber; Psycho
  Headbutt → Alex Slash Elbow.
- Alex: SA I Hyper Bomb → Ken SA II Shinryuken; SA II Boomerang Raid → Ibuki SA III Yami Shigure; SA III Stun
  Gun Headbutt → Gill Seraphic Wing; Air Knee Smash → Yun Kobokushi; Power Bomb → Elena Rhino Horn; Flash Chop
  → Makoto Fukiage; Air Stampede → Yang Byakko Soushouda; Slash Elbow → Ibuki Raida; Spiral DDT → Q Dashing
  Leg Attack.
- Ryu: SA I Shinkuu Hadoken → Q SA I Critical Combo Attack; SA III Denjin Hadoken → Q SA I Critical Combo
  Attack; SA II Shin Shoryuken → Dudley SA I Rocket Uppercut; Shoryuken → Gill Moonsault Knee Drop; Hadoken →
  Ibuki Kasumi Gake; Tatsumaki Senpukyaku → Elena Rhino Horn; Joudan Sokutou Geri → Yun Zesshou Hohou.
- Yun: SA III Genei Jin → Necro SA III Electric Snake; SA II Sourai Rengeki → Necro SA III Electric Snake; SA
  I You Hou → Dudley SA II Rolling Thunder; Zenpou Tenshin → Elena Scratch Wheel; Tetsuzan Kou → Sean Tackle;
  Kobokushi → Twelve N.D.L.; Nishoukyaku → Ibuki Tsumuji; Zesshou Hohou → Elena Spin Scythe.
- Dudley: SA I Rocket Uppercut → Gouki SA II Messatsu Gou Shoryu; SA II Rolling Thunder → Gill Meteor Strike;
  SA III Corkscrew Blow → Urien SA II Temporal Thunder; Jet Upper → Remy Rising Rage Flash; Punch and Cross →
  Ryu Tatsumaki Senpukyaku; Cross Counter → Gouki Shakunetsu Hadoken; Machine Gun Blow → Alex Flash Chop;
  Ducking → Sean Tackle; Short Swing Blow → Ibuki Tsuiji Goe.
- Necro: SA I Magnetic Storm → Gouki SA I Messatsu Gou Hadou; SA III Electric Snake → Gouki SA I Messatsu Gou
  Hadou; SA II Slam Dance → Gouki SA III Messatsu Gou Rasen; Snake Fang → Remy Light of Virtue (high); Denji
  Blast → Necro Flying Viper; Tornado Hook → Necro Snake Fang; Flying Viper → Elena Scratch Wheel; Rising
  Cobra → Remy Light of Virtue (high).
- Hugo: SA I Gigas Breaker → Urien SA II Temporal Thunder; SA II Megaton Press → Ryu SA I Shinkuu Hadoken; SA
  III Hammer Frenzy → Chun-Li SA I Kikoushou; Moonsault Press → Yang Kaihou; Meat Squasher → Oro Oni Yanma;
  Shootdown Backbreaker → Dudley Ducking; Giant Palm Bomber → Alex Air Knee Smash; Monster Lariat → Urien
  Chariot Tackle; Ultra Throw → Yang Tourou Zan.
- Ibuki: SA III Yami Shigure → Ken SA III Shippu Jinraikyaku; SA II Yoroi Doshi → Sean SA III Hyper Tornado;
  Kazekiri → Gouki Tatsumaki Zankuukyaku; Raida → Gouki Gou Hadoken; Hien → Remy Rising Rage Flash; Tsuiji Goe
  → Ken Shoryuken; Tsumuji → Ryu Hadoken; Kubiori → Necro Rising Cobra; Kasumi Gake → Ken Shoryuken.
- Elena: SA I Spinning Beat → Alex SA III Stun Gun Headbutt; SA II Brave Dance → Elena SA I Spinning Beat; SA
  III Healing → Necro SA I Magnetic Storm; Scratch Wheel → Oro Oni Yanma; Rhino Horn → Yang Tourou Zan; Mallet
  Smash → Q Dashing Leg Attack; Lynx Tail → Yang Byakko Soushouda; Spin Scythe → Chun-Li Spinning Bird Kick.
- Oro: SA III Tengu Stone → Yang SA II Tenshin Senkyuutai; SA II Yagyou Dama → Yun SA II Sourai Rengeki; SA I
  Kishin Riki → Alex SA III Stun Gun Headbutt; SA II Yagyou Dama, two-punch version → Dudley SA I Rocket
  Uppercut; Oni Yanma → Sean Dragon Smash; Niou Riki → Alex Air Knee Smash; Nichirin Shou → Oro Jinchuu
  Watari; Jinchuu Watari → Twelve N.D.L.
- Yang: SA III Sei-ei Enbu → Gill Meteor Strike; SA I Raishin Mahhaken → Sean SA III Hyper Tornado; SA II
  Tenshin Senkyuutai → Sean SA III Hyper Tornado; Zenpou Tenshin → Ryu Tatsumaki Senpukyaku; Kaihou → Twelve
  N.D.L. (kick); Tourou Zan → Twelve A.X.E.; Senkyuutai → Ryu Joudan Sokutou Geri; Byakko Soushouda → Ibuki
  Tsumuji.
- Ken: SA I Shoryu Reppa → Makoto SA I Seichuusen Godanzuki; SA II Shinryuken → Yang SA I Raishin Mahhaken; SA
  III Shippu Jinraikyaku → Urien SA III Aegis Reflector; Shoryuken → Necro Denji Blast; Hadoken → Gouki
  Shakunetsu Hadoken; Tatsumaki Senpukyaku → Ibuki Raida.
- Sean: SA I Hadou Burst → Ibuki SA III Yami Shigure; SA II Shoryu Cannon → Ken SA I Shoryu Reppa; SA III
  Hyper Tornado → Gouki SA III Messatsu Gou Rasen; Sean Tackle → Urien Metallic Sphere; Dragon Smash → Ryu
  Shoryuken; Ryuubi Kyaku → Oro Nichirin Shou; Zenten (roll) → Yun Kobokushi; Tornado → Ibuki Tsumuji.
- Urien: SA I Tyrant Slaughter → Makoto SA II Abare Tosanami; SA II Temporal Thunder → Remy SA III Blue
  Nocturne; SA III Aegis Reflector → Sean SA II Shoryu Cannon; Chariot Tackle → Sean Ryuubi Kyaku; Violence
  Knee Drop → Dudley Ducking; Metallic Sphere → Ryu Joudan Sokutou Geri; Dangerous Headbutt → Urien Dangerous
  Headbutt.
- Gouki: SA I Messatsu Gou Hadou → Chun-Li SA III Tensei Ranka; SA II Messatsu Gou Shoryu → Yun SA I You Hou;
  SA III Messatsu Gou Rasen → Yun SA II Sourai Rengeki; Gou Shoryuken → Makoto Fukiage; Gou Hadoken → Necro
  Rising Cobra; Tatsumaki Zankuukyaku → Oro Nichirin Shou; Shakunetsu Hadoken → Gouki Tatsumaki Zankuukyaku;
  Hyakkishuu → Chun-Li Hazan Shuu.
- Chun-Li: SA I Kikoushou → Gill Meteor Strike; SA II Houyoku Sen → Alex SA II Boomerang Raid; SA III Tensei
  Ranka → Remy SA I Light of Justice; Spinning Bird Kick → Gill Moonsault Knee Drop; Hyakuretsu Kyaku → Gill
  Psycho Headbutt; Kikouken → Urien Dangerous Headbutt; Hazan Shuu → Yang Byakko Soushouda.
- Makoto: SA II Abare Tosanami → Chun-Li SA III Tensei Ranka; SA III Tanden Renki → Gouki SA I Messatsu Gou
  Hadou; SA I Seichuusen Godanzuki → Sean SA III Hyper Tornado; Fukiage → Gouki Tatsumaki Zankuukyaku; Oroshi
  → Sean Tornado; Hayate → Gill Psycho Headbutt; Karakusa → Q Dashing Head Attack.
- Q: SA I Critical Combo Attack → Ken SA I Shoryu Reppa; SA II Deadly Double Combination → Yang SA I Raishin
  Mahhaken; SA III Total Destruction → Elena SA III Healing; Dashing Head Attack → Sean Ryuubi Kyaku; Dashing
  Leg Attack → Chun-Li Hazan Shuu; High Speed Barrage → Ibuki Kasumi Gake; Capture and Deadly Blow → Hugo
  Monster Lariat.
- Twelve: SA I X.N.D.L. → Gouki SA III Messatsu Gou Rasen; SA III X.C.O.P.Y. → Gouki SA III Messatsu Gou
  Rasen; A.X.E. → Elena Spin Scythe; N.D.L. → Makoto Oroshi; N.D.L. (kick) → Elena Lynx Tail.
- Remy: SA I Light of Justice → Makoto SA II Abare Tosanami; SA III Blue Nocturne → Urien SA II Temporal
  Thunder; SA II Supreme Rising Rage Flash → Yun SA II Sourai Rengeki; Rising Rage Flash → Ibuki Tsuiji Goe;
  Light of Virtue (high) → Dudley Short Swing Blow; Light of Virtue (low) → Ryu Hadoken; Cold Blue Kick →
  Dudley Ducking.

**Evidence:** As in the fixed-set entry. The loadouts were drawn from the same pools as the random
imbalanced cheat. `git apply --check` against main: applies.

**Revisions:** sfiii3nr1 (990512, Japan, no CD) only. Others not checked.

**Caveats:**

- Not tested.
- Repeats are kept as drawn: Ryu's SA I and SA III are both Q's Critical Combo Attack, and some
  fighters get one of their own moves back on another input (Elena's SA II is her SA I Spinning Beat,
  Necro's Denji Blast is his Flying Viper).
- The pools leave out command throws, air-only moves, and super arts that throw or start a lasting
  mode. The inputs of those moves are still replaced.
- The other caveats of the fixed-set entry apply (colours, Gill's EX, projectile limit, super art
  gauge).
- No ROM built (ask for one).

## Every fighter's special moves and super arts move like other fighters' moves (a fixed set)

**Source diff:** `patches/specials-move-like-other-specials.diff`
**BPS:** `sf3_ggpatch/specials-move-like-other-specials/` (simm1.0-.3)
**Changes:** 3790 bytes. 3233 in the cheat area (06700000-0670182F: the `Player_attack` hook, the ghost code,
the donor tables `cheat_motion_set_*`, and the small hooks below). 557 outside: literal-pool entries and
table entries (2-3 bytes each) that held the addresses of `Player_attack`, `pull_effect_work`,
`effect_work_pull_link`, `sound_request`, `sound_request_pan`, `grade_add_att_renew`,
`grade_add_onaji_waza`, `comm_quax`, `comm_quay` and `Player_catch`, now the hooks.
**Recorded:** 2026-12-06 18:24:05

Tags: `demo-ready` `play-start` `video-ready`

**Mechanism:** Each ground special, ground super art, air special and air super art keeps its own
animation, hit boxes, attack and projectiles, but the fighter moves (sideways and up and down) as another
fighter's move would. Specials take other specials' motion, super arts take the motion of super arts that
move the fighter, and air moves take ground moves' motion (2026-12-06: super arts and air moves added; the
specials' donors did not change). This is different from
"Every fighter's special moves are other fighters' special moves (a fixed set)", which swaps the whole move.

A special's movement is not one table: the move's routine (`plxx_extra_attack_table[player_number]`, the
`PLPAT*.c` files) starts mvxy data (`setup_mvxy_data`, `add_mvxy_speed`, `cal_mvxy_speed`) at animation
cues (`cg_type` 20, 30, ...), lands through `jumping_union_process` (`PLS01.c`), and animation frames add
their own steps (`cg_add_xy`, `step_xy_table` in `check_cgd_patdat`, `CHARMOVE.c`). So the cheat runs the
donor move on a ghost and copies its movement:

- When a move starts (`routine_no[3] == RN3_START`, `wk->as` in rows 0-17 of
  `asstbl_sa_ground[player_number]` (slots 20-37: super arts, then specials) or of
  `asstbl_sa_air[player_number]` (slots 38-55)), the fighter is copied into `dbg_parts_plw[id]`
  (debug-menu RAM at 020243D8, not used in play) and made into the donor: `player_number`,
  `charset_id = plid_data[donor]` and `set_char_base_data` (the donor's animation, step and mvxy tables),
  `as` = the donor's ground row for the same strength, `routine_no[2]` = the donor's routine. The ghost
  always starts at height 0, so an air move's ghost does a ground move, and the fighter moves by its
  distance from there.
- Each frame the ghost runs the donor's routine. Before that, the opponent is copied into
  `dbg_parts_plw[2 + id]` and the ghost's `target_adrs`, `hit_adrs` and `dmg_adrs` point at the copy, so
  script commands that move or stop the target can't change the real one. While the ghost runs,
  `dbg_parts_sel` is 0x5A, and hooks make `pull_effect_work` and `effect_work_pull_link` return -1 (no
  effects or projectiles), `sound_request` and `sound_request_pan` do nothing, `grade_add_att_renew` and
  `grade_add_onaji_waza` do nothing, and `comm_quax` and `comm_quay` (screen shake) do nothing. The ghost
  is never drawn or put in the hit queue (`hit_push_request` is only called for `plw[0]` and `plw[1]`).
  The ghost stops when it leaves the attack state or its animation ends (`cg_type` 0xFF).
- The fighter's own move runs at its own private position, as in "Special moves swap their sideways and
  up-down movement": its distance from its start is kept in `pt_free[12-19]`, so its own landing checks
  and timing work as usual. After it, the fighter is shown at the start plus the ghost's distance from the
  ghost's start. The start's sideways position is worked out again each frame from where the fighter is
  shown, so walls and pushing still count.
- `process_attack` (`PLS00.C`) only ends a move whose animation is over at height 0. So once the ghost
  has stopped, a fighter still above the ground drops with gravity, and if the move's animation is over in
  the air, they fall as from a neutral jump (`cheat_fall`, as in the swap cheat).
- Hit-grabs (2026-12-07 fix): a hit-grab such as Ibuki's Raida could connect while the borrowed motion
  had the fighter in the air. The grab state only lands air throws, so the fighter stayed in the air and
  could not move until hit. A hook on `Player_catch` (`PLPCA.c`) now puts the fighter back at the height
  their own move had on the grab's first frame, if the grab starts within 30 frames (`Game_timer`) of the
  borrowed move's last frame (stored in `pt_free[10-11]`).

The donors (own move ← motion of): anti-air moves take rush or other moves' motion, projectiles take
anti-air or rush motion, rushes take anti-air motion, other moves take rush or anti-air motion, with no
donor fighter twice for one fighter. Command throws keep their own motion (Alex Power Bomb and Spiral
DDT, Hugo Moonsault Press, Meat Squasher, Shootdown Backbreaker and Ultra Throw, Makoto Karakusa, Q Capture
and Deadly Blow, Yun and Yang Zenpou Tenshin, Oro Niou Riki), as do specials not listed.

- Gill: Cyber Lariat ← Ryu Shoryuken; Moonsault Knee Drop ← Chun-Li Spinning Bird Kick; Pyrokinesis ← Remy
  Rising Rage Flash; Psycho Headbutt ← Ibuki Hien.
- Alex: Air Knee Smash ← Ken Tatsumaki Senpukyaku; Flash Chop ← Gouki Gou Shoryuken; Air Stampede ← Dudley Jet
  Upper; Slash Elbow ← Sean Dragon Smash.
- Ryu: Shoryuken ← Makoto Hayate; Hadoken ← Ibuki Kazekiri; Tatsumaki Senpukyaku ← Elena Scratch Wheel; Joudan
  Sokutou Geri ← Sean Tackle.
- Yun: Tetsuzan Kou ← Yang Kaihou; Kobokushi ← Alex Air Knee Smash; Nishoukyaku ← Dudley Machine Gun Blow;
  Zesshou Hohou ← Necro Tornado Hook.
- Dudley: Jet Upper ← Necro Flying Viper; Punch and Cross ← Urien Chariot Tackle; Cross Counter ← Elena Rhino
  Horn; Machine Gun Blow ← Oro Oni Yanma; Ducking ← Gill Psycho Headbutt; Short Swing Blow ← Ryu Shoryuken.
- Necro: Snake Fang ← Q Dashing Head Attack; Denji Blast ← Hugo Monster Lariat; Tornado Hook ← Remy Rising
  Rage Flash; Flying Viper ← Ken Shoryuken; Rising Cobra ← Yang Senkyuutai.
- Hugo: Giant Palm Bomber ← Gouki Gou Shoryuken; Monster Lariat ← Dudley Jet Upper.
- Ibuki: Kazekiri ← Alex Slash Elbow; Raida ← Elena Spin Scythe; Hien ← Sean Dragon Smash; Tsuiji Goe ← Remy
  Cold Blue Kick; Tsumuji ← Makoto Fukiage; Kubiori ← Yun Nishoukyaku; Kasumi Gake ← Gouki Tatsumaki
  Zankuukyaku.
- Elena: Scratch Wheel ← Ibuki Tsumuji; Rhino Horn ← Yang Kaihou; Mallet Smash ← Yun Zesshou Hohou; Lynx Tail
  ← Alex Air Knee Smash; Spin Scythe ← Necro Denji Blast.
- Oro: Oni Yanma ← Chun-Li Spinning Bird Kick; Nichirin Shou ← Gill Psycho Headbutt; Jinchuu Watari ← Ryu
  Shoryuken.
- Yang: Kaihou ← Gill Cyber Lariat; Tourou Zan ← Remy Rising Rage Flash; Senkyuutai ← Ryu Tatsumaki
  Senpukyaku; Byakko Soushouda ← Ken Shoryuken.
- Ken: Shoryuken ← Ryu Joudan Sokutou Geri; Hadoken ← Gouki Gou Shoryuken; Tatsumaki Senpukyaku ← Dudley Jet
  Upper.
- Sean: Sean Tackle ← Makoto Fukiage; Dragon Smash ← Ibuki Hien; Ryuubi Kyaku ← Ken Tatsumaki Senpukyaku;
  Zenten (roll) ← Elena Scratch Wheel; Tornado ← Yun Nishoukyaku.
- Urien: Chariot Tackle ← Yang Kaihou; Violence Knee Drop ← Makoto Hayate; Metallic Sphere ← Alex Air Knee
  Smash; Dangerous Headbutt ← Sean Tackle.
- Gouki: Gou Shoryuken ← Dudley Machine Gun Blow; Gou Hadoken ← Necro Denji Blast; Tatsumaki Zankuukyaku ← Oro
  Oni Yanma; Shakunetsu Hadoken ← Urien Chariot Tackle; Hyakkishuu ← Elena Rhino Horn.
- Chun-Li: Spinning Bird Kick ← Q Dashing Head Attack; Hyakuretsu Kyaku ← Hugo Monster Lariat; Kikouken ← Gill
  Psycho Headbutt; Hazan Shuu ← Ryu Shoryuken.
- Makoto: Fukiage ← Yang Senkyuutai; Oroshi ← Remy Rising Rage Flash; Hayate ← Ken Shoryuken.
- Q: Dashing Head Attack ← Gouki Gou Shoryuken; Dashing Leg Attack ← Alex Slash Elbow; High Speed Barrage ←
  Dudley Jet Upper.
- Twelve: A.X.E. ← Elena Spin Scythe; N.D.L. ← Sean Dragon Smash; N.D.L. (kick) ← Makoto Fukiage.
- Remy: Rising Rage Flash ← Sean Tornado; Light of Virtue (high) ← Ibuki Kazekiri; Light of Virtue (low) ←
  Gouki Tatsumaki Zankuukyaku; Cold Blue Kick ← Elena Scratch Wheel.

Super arts and air moves (own move ← motion of): super arts and air super arts take the motion of a ground
super art that moves the fighter (not Seraphic Wing, Shinkuu and Denjin Hadoken, Magnetic Storm, Electric
Snake, Yoroi Doshi, Healing, Yagyou Dama, Hadou Burst, Temporal Thunder, Aegis Reflector, Messatsu Gou
Hadou, Kikoushou, X.N.D.L. and Light of Justice), and air specials take a ground anti-air or rush's motion,
with no donor fighter twice for one fighter. Throw super arts keep their own motion (Alex Hyper Bomb, Necro
Slam Dance, Hugo Gigas Breaker, Oro Kishin Riki, Q Total Destruction, Ibuki Yoroi Doshi, Gouki Shun Goku
Satsu), as do Twelve's X.C.O.P.Y. and air dashes.

- Gill: Meteor Strike ← Alex SA II Boomerang Raid; Seraphic Wing ← Yun SA II Sourai Rengeki.
- Alex: SA II Boomerang Raid ← Yun SA I You Hou; SA III Stun Gun Headbutt ← Hugo SA II Megaton Press.
- Ryu: SA I Shinkuu Hadoken ← Yang SA I Raishin Mahhaken; SA III Denjin Hadoken ← Ken SA I Shoryu Reppa; SA II
  Shin Shoryuken ← Urien SA I Tyrant Slaughter; air Tatsumaki Senpukyaku ← Yun Nishoukyaku.
- Yun: SA III Genei Jin ← Gouki SA II Messatsu Gou Shoryu; SA II Sourai Rengeki ← Chun-Li SA II Houyoku Sen;
  SA I You Hou ← Makoto SA II Abare Tosanami.
- Dudley: SA I Rocket Uppercut ← Makoto SA I Seichuusen Godanzuki; SA II Rolling Thunder ← Q SA I Critical
  Combo Attack; SA III Corkscrew Blow ← Remy SA III Blue Nocturne.
- Necro: SA I Magnetic Storm ← Gill Meteor Strike; SA III Electric Snake ← Alex SA II Boomerang Raid.
- Hugo: SA II Megaton Press ← Alex SA III Stun Gun Headbutt; SA III Hammer Frenzy ← Ryu SA II Shin Shoryuken.
- Ibuki: SA III Yami Shigure ← Dudley SA I Rocket Uppercut; SA I Kasumi Suzaku (air) ← Hugo SA II Megaton
  Press; Kunai (air) ← Yang Kaihou.
- Elena: SA I Spinning Beat ← Ken SA I Shoryu Reppa; SA II Brave Dance ← Sean SA II Shoryu Cannon; SA III
  Healing ← Urien SA I Tyrant Slaughter.
- Oro: SA III Tengu Stone ← Gouki SA II Messatsu Gou Shoryu; SA II Yagyou Dama ← Makoto SA II Abare Tosanami;
  SA II Yagyou Dama, two-punch version ← Q SA I Critical Combo Attack; air Nichirin Shou ← Alex Air Knee
  Smash; air Jinchuu Watari ← Necro Denji Blast.
- Yang: SA III Sei-ei Enbu ← Q SA II Deadly Double Combination; SA I Raishin Mahhaken ← Alex SA II Boomerang
  Raid; SA II Tenshin Senkyuutai ← Yun SA II Sourai Rengeki.
- Ken: SA I Shoryu Reppa ← Yun SA I You Hou; SA II Shinryuken ← Hugo SA II Megaton Press; SA III Shippu
  Jinraikyaku ← Ibuki SA III Yami Shigure; air Tatsumaki Senpukyaku ← Oro Oni Yanma.
- Sean: SA I Hadou Burst ← Yang SA I Raishin Mahhaken; SA II Shoryu Cannon ← Urien SA I Tyrant Slaughter; SA
  III Hyper Tornado ← Gouki SA II Messatsu Gou Shoryu.
- Urien: SA I Tyrant Slaughter ← Gouki SA III Messatsu Gou Rasen; SA II Temporal Thunder ← Chun-Li SA II
  Houyoku Sen; SA III Aegis Reflector ← Q SA I Critical Combo Attack.
- Gouki: SA I Messatsu Gou Hadou ← Q SA II Deadly Double Combination; SA II Messatsu Gou Shoryu ← Remy SA III
  Blue Nocturne; SA III Messatsu Gou Rasen ← Gill Meteor Strike; Kongou Kokuretsu Zan ← Alex SA II Boomerang
  Raid; SA I Messatsu Gou Hadou (air) ← Ryu SA II Shin Shoryuken; SA III Messatsu Gou Rasen (air) ← Yun SA II
  Sourai Rengeki; air Zanku Hadoken ← Ken Shoryuken; air Tatsumaki Zankuukyaku ← Sean Dragon Smash.
- Chun-Li: SA I Kikoushou ← Yun SA I You Hou; SA II Houyoku Sen ← Dudley SA I Rocket Uppercut; SA III Tensei
  Ranka ← Ibuki SA III Yami Shigure.
- Makoto: SA II Abare Tosanami ← Elena SA I Spinning Beat; SA III Tanden Renki ← Sean SA II Shoryu Cannon; SA
  I Seichuusen Godanzuki ← Urien SA I Tyrant Slaughter; air Tsurugi ← Ibuki Kazekiri.
- Q: SA I Critical Combo Attack ← Chun-Li SA II Houyoku Sen; SA II Deadly Double Combination ← Makoto SA II
  Abare Tosanami.
- Twelve: SA I X.N.D.L. ← Q SA I Critical Combo Attack; SA II X.F.L.A.T. (air) ← Remy SA III Blue Nocturne;
  air D.R.A. ← Yun Nishoukyaku; air A.X.E. ← Yang Kaihou.
- Remy: SA I Light of Justice ← Gill Meteor Strike; SA III Blue Nocturne ← Alex SA II Boomerang Raid; SA II
  Supreme Rising Rage Flash ← Ryu SA II Shin Shoryuken.

**Evidence:** `Player_attack` (`PLPAT.c`) calls `plxx_extra_attack_table[wk->player_number](wk)` for
`routine_no[2] > 15`. `dbg_parts_plw[4]` (`CMD_MAIN.c`, 020243D8) and `dbg_parts_sel` (020243D4) are only
used by the debug menu's parts tool. `pt_free` is used nowhere in the game. The ghost's routines write
through the shared `cp`, `sa` and `py` pointers only in taunts, which are never donors. The donor super
arts write only their own work, the target (the copy) and effects (blocked); `round_slow_flag` is only
written by Gill's Resurrection and Urien's routines, not donors. The
build moved nothing outside the cheat area.

**Revisions:** sfiii3nr1 (the project's ROM set); others not checked.

**Caveats:**

- Ground specials tested by the user in MAME (2026-12-06): work. Super arts and air moves (added later
  the same day): not tested.
- Normals, throws and the moves listed above move as usual. The EX version takes the donor's EX motion.
- A super art's freeze and super effects are the fighter's own; only the movement is the donor's.
- An air move's motion starts from the fighter's height in the air, so a fighter can go higher than a
  jump. They drop when the ghost ends.
- The movement lasts as long as the shorter of the two moves. A fighter left in the air drops or falls.
- Projectiles and effects of the fighter's own move start from the private position (where the fighter
  would be with the move's own movement), not where it is shown.
- Moves that change on a hit (for example rushes that stop on contact) move as the donor's move does on a
  whiff, since the ghost never hits.
- The ghost uses the random number generator for sounds, so the game's random sequence changes.
- Don't use with the debug menu's parts tool. Can't be used with other cheats that hook `Player_attack`.

## Every fighter's special moves and super arts move like other fighters' moves (new ones each game)

**Source diff:** `patches/specials-move-like-other-specials-random.diff`
**BPS:** `sf3_ggpatch/specials-move-like-other-specials-random/` (simm1.0-.3)
**Changes:** 4290 bytes. 3498 in the cheat area (06700000-06700E59: the hooks, the ghost code,
`cheat_motion_pick`, the pools and `cheat_motion_roles`). 792 outside: literal-pool and table entries
(2-3 bytes each) that held the addresses of `Player_attack`, `Sel_PL_3rd`, `pull_effect_work`,
`effect_work_pull_link`, `sound_request`, `sound_request_pan`, `grade_add_att_renew`,
`grade_add_onaji_waza`, `comm_quax`, `comm_quay` and `Player_catch`, now the hooks.
**Recorded:** 2026-12-06 19:40:49

Tags: `demo-ready` `play-start` `video-ready`

**Mechanism:** The random version of "Every fighter's special moves and super arts move like other
fighters' moves (a fixed set)", in the way "Every fighter's special moves are random other fighters' special moves (a new set each
game)" is the random version of its fixed set.
The ghost, the private position, the drop and the hit-grab fix are the same as there. Only the choice of donor is new:

- `cheat_motion_roles[player_number][k]` gives each move (k 0-17: ground rows 0-17 of `asstbl_sa_ground`;
  18-35: rows 0-17 of `asstbl_sa_air`) a role, or -1 for none: 0 anti-air, 1 projectile, 2 rush, 3 other,
  4 super art, 5 air special, 6 air super art. The specials' roles are the ones from that cheat;
  command throws, throw super arts, X.C.O.P.Y. and Twelve's air dashes have none.
- Each role has a pool of ground donor moves: anti-airs take a rush (`cheat_motion_rush`, 24 moves);
  projectiles, other moves and air specials take an anti-air or a rush (`cheat_motion_aa`, 15, then the
  rushes); rushes take an anti-air; super arts and air super arts take a ground super art that moves the
  fighter (`cheat_motion_supers`, 31).
- `cheat_motion_pick` runs a seed through every move with a role, in order (`x = x * 1103515245 +
  12345`), and each takes the move at `(x >> 16) % pool size`, stepping on past donor fighters the
  fighter already has (and the fighter itself).
- The seed is `unused_flag_a` (player 1 side) or `unused_flag_b` (player 2 side), two bytes the game
  clears at power-on and never uses. A hook on `Sel_PL_3rd` (`sel_pl.c`) draws a new one
  (`random_16_com() & 0xFF`, never 0) when a player picks a character at the start of a new game
  (`Continue_Coin[ID] == 0`), not after a continue. With no seed yet, one is drawn on first use.

**Evidence:** As in the fixed-set entry. `unused_flag_a` and `unused_flag_b` (`work.h`) are only cleared at
power-on. The build moved nothing outside the cheat area.

**Revisions:** sfiii3nr1 (the project's ROM set); others not checked.

**Caveats:**

- Tested by the user in MAME (2026-12-07): works. The first build left Ibuki stuck in the air after her
  Raida (half-circle back + punch) hit; the `Player_catch` hook (see the fixed-set entry) fixed it, and the
  user tested the fix.
- The same caveats as the fixed-set entry (projectiles start from the private position, rushes move as on
  a whiff, an air move can go higher than a jump, the random sequence changes).
- A continue keeps the side's donors. Picking the character again at a new game gives new ones.
- With only 256 seeds, some sets repeat.
- Can't be used with the fixed-set version or the other cheats that hook `Player_attack`, or with
  "Every fighter's special moves are random other fighters' special moves (a new set each game)" (it uses
  the same seed bytes).
