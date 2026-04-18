- Rollers and NPCs get pushed into separate arrays. `rollers` gets sorted alphabetically, NPC's by dex mod:
<img width="303" height="112" alt="1" src="https://github.com/user-attachments/assets/9a86250c-a15c-417c-b6dd-5fe7dc1f4619" />

- Single representative NPC (fastest) pushed onto rollers: remaining NPCs inserted (ordered by dex mod) after it later
<img width="566" height="130" alt="2" src="https://github.com/user-attachments/assets/1ce18064-4ff0-4a99-b1f6-6ad09b151d8e" />

- Find the fastest combatant, shift everyone below its index off and push to bottom
<img width="318" height="129" alt="3" src="https://github.com/user-attachments/assets/a1777a33-35bd-4241-8cb7-de5c34108877" />

- NPCs inserted
<img width="487" height="197" alt="4" src="https://github.com/user-attachments/assets/ee353e87-d2d4-4f5c-9eab-23c75b30199b" />


"Clockwise order" = alphabetical order of PCs, followed by representative NPC. If an NPC won initiative, PCs would follow in alpha order.