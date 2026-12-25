# MapleStory Classic World – EXP-per-cast calculator

**[Open the calculator](https://ofirgaash1.github.io/maplestory-classic-exp-calc/)** (Hebrew interface)

Enter your stats and skill levels, and it ranks every monster by the EXP you get per use of your best skill. Each monster is killed 1,000 times in a simulation that includes defense, elements, level gap, misses and criticals.

- **Classes:** Fighter, Page, Spearman, Hunter, Crossbowman, Assassin, Bandit, Wizard (Ice/Lightning), Wizard (Fire/Poison), Cleric: every second job.
- **Quick start:** pick a class and a level, and *automatic fill* enters a typical character (AP and skill order from the guides, a shop weapon, modest gear). Then correct what differs from yours. Your earlier numbers are kept, one click away.
- **Per monster:** best skill, casts to kill, EXP per cast. Click or tap a monster to see what is missing to kill it in one cast fewer.
- **What if:** more levels, gear, potions or crit.
- **Several monsters at once:** set how many are in range, and area skills are counted on all of them.
- **Final Attack:** counted as an attack of its own after 25% of the skill's uses, and shown ("+ FA") only when it pays off.
- **Burn and poison:** one tick a second, refreshed and not stacked by a new cast, ignoring M.DEF. The guides disagree whether the number in the skill text is the total or the damage of every tick, and nobody has published a measurement. The default is the total, with a setting for the other reading.
- **Not included:** attack speed (the figures are per use, not per second), Axe Mastery's bleed, Rush, Power Knockback, and archers' weaker point-blank hit.
- **Your inputs stay in your browser** (localStorage). *Export data* downloads them with the results as JSON.

## Contributing

Everything is in one file, `index.html`: plain JavaScript, no build step. Open it in a browser and edit.

- **Wrong damage?** [Open an issue](https://github.com/ofirgaash1/maplestory-classic-exp-calc/issues) with your stats, the monster and the damage you see in game.
- **Adding a class:** add its attack skills to `SKILLS`, passives to `PASSIVES`, an entry to `CLASSES`, and the skill point order to `SKILL_ORDER` for the automatic fill and the example character. Weapon multipliers are in `WEAPONS`; what differs between job groups (main stat, Accuracy) is in `KINDS`.

## Sources and license

- The code is under the [MIT License](LICENSE). The license does not cover the data and images below.
- Monster stats and skill tables: Data from [OSMS Data Explorer](https://osmsdataexplorer.com), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Fields were selected and reshaped.
- Formulas: [NiaDB](https://meowdb.com/msclassic/guides/explaining-the-damage-formula), [ms-classic.com](https://ms-classic.com/tools/formulas), [FullBoosts](https://fullboosts.com/blog/maplestory-classic/articles/maplestory-classic-damage-formula-guide) and [henesys.gg](https://henesys.gg/guides/formulas). Burn and poison: [mapleclassic.guide](https://mapleclassic.guide/classes/fire-poison). They are community research, not officially confirmed.
- Typical characters: AP and skill order from the class guides at [ms-classic.com](https://ms-classic.com/guides).
- MapleStory, its names and the monster images belong to Nexon. This is an unofficial fan project.
