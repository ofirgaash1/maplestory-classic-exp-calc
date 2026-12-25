# MapleStory Classic World – EXP-per-cast calculator

**[Open the calculator](https://ofirgaash1.github.io/maplestory-classic-mage-calc/)** (Hebrew interface)

Enter your stats and skill levels, and it ranks every monster by the EXP you get per use of your best skill. Each monster is killed 1,000 times in a simulation that includes defense, elements, level gap, misses and criticals.

- **Classes:** Wizard (Ice/Lightning), Cleric, Assassin, Bandit.
- **Per monster:** best skill, casts to kill, EXP per cast. Click or tap a monster to see what is missing to kill it in one cast fewer.
- **What if:** more levels, gear, potions or crit.
- **Your inputs stay in your browser** (localStorage). *Export data* downloads them with the results as JSON.

## Contributing

Everything is in one file, `index.html`: plain JavaScript, no build step. Open it in a browser and edit.

- **Wrong damage?** [Open an issue](https://github.com/ofirgaash1/maplestory-classic-mage-calc/issues) with your stats, the monster and the damage you see in game.
- **Adding a class:** add its attack skills to `SKILLS`, passives to `PASSIVES`, an entry to `CLASSES` and an example character to `DEFAULT_PROFILES`. A class with another main stat also needs an entry in `KINDS`.

## Sources and license

- The code is under the [MIT License](LICENSE). The license does not cover the data and images below.
- Monster stats and skill tables: Data from [OSMS Data Explorer](https://osmsdataexplorer.com), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Fields were selected and reshaped.
- Formulas: [NiaDB](https://meowdb.com/msclassic/guides/explaining-the-damage-formula), [ms-classic.com](https://ms-classic.com/tools/formulas) and [FullBoosts](https://fullboosts.com/blog/maplestory-classic/articles/maplestory-classic-damage-formula-guide). They are community research, not officially confirmed.
- MapleStory, its names and the monster images belong to Nexon. This is an unofficial fan project.
