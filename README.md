# Arcane-Forge
PRD

ARCANE FORGE

Product Requirements Document & Development Blueprint

Project Type: 3D Third-Person Action RPG
Platform: Web Browser (Desktop-first)
Technology: Three.js, JavaScript, HTML, CSS
Game Mode: Single Player
Development Priority: Core Gameplay > Game Systems > Content > Visual Polish

---

1. PROJECT OVERVIEW

1.1 Project Description

ARCANE FORGE adalah game 3D Third-Person Action RPG dengan tema fantasy, mining, blacksmithing, elemental magic, dan dungeon exploration.

Pemain berperan sebagai seorang apprentice blacksmith yang menjelajahi dunia Eldoria untuk menemukan mineral, mengolah material menjadi equipment, dan menghadapi berbagai monster serta boss di dalam dungeon.

Game memiliki tiga tingkatan dungeon utama. Setiap dungeon memiliki lingkungan, musuh, material, mekanik, dan boss yang berbeda.

Pemain harus melakukan eksplorasi secara manual untuk menemukan dungeon key yang digunakan membuka gerbang boss. Kunci tidak dijatuhkan oleh monster.

Tujuan akhir permainan adalah mengumpulkan empat Elemental Cores, membuat Legendary Equipment, mencapai dungeon terakhir, dan mengalahkan final boss untuk memulihkan Arcane Core.

1.2 Development Philosophy

Prioritas pengerjaan:

1. Seluruh mekanik inti harus berfungsi.
2. Semua fitur saling terhubung.
3. Seluruh dungeon dapat diselesaikan.
4. Seluruh boss dapat dikalahkan.
5. Progression dan ending berjalan dengan benar.
6. Visual dan animasi ditingkatkan setelah gameplay stabil.

Gunakan placeholder 3D, primitive geometry, material sederhana, dan asset AI yang tersedia.

Jangan menunda implementasi fitur hanya karena asset final belum tersedia.

---

2. GAME OBJECTIVES

2.1 Main Objective

Pemain harus:

- Mengumpulkan material melalui mining.
- Membuat dan meningkatkan equipment.
- Menjelajahi tiga dungeon.
- Menemukan dungeon key secara manual.
- Mengalahkan tiga dungeon boss.
- Mengumpulkan Elemental Cores.
- Membuat Legendary Equipment.
- Mengalahkan final boss.
- Menyelesaikan cerita utama.

2.2 Core Gameplay Loop

Mining → Collect Materials → Return to Village → Craft Equipment → Explore Dungeon → Find Dungeon Key → Unlock Boss Gate → Defeat Boss → Obtain Rare Materials → Upgrade Equipment → Unlock Next Dungeon.

Seluruh sistem harus mendukung gameplay loop tersebut.

---

3. STORY AND WORLD DESIGN

3.1 World Background

Dunia bernama Eldoria.

Dahulu, Eldoria memiliki sumber energi sihir bernama Arcane Core. Namun, sebuah peristiwa bernama Arcane Collapse menyebabkan energi tersebut terpecah dan tersebar di berbagai wilayah.

Akibatnya, monster mulai bermunculan dan beberapa wilayah berubah menjadi dungeon berbahaya.

Pemain adalah seorang apprentice blacksmith yang menemukan kemampuan untuk mengolah mineral biasa maupun mineral magis menjadi equipment khusus.

Perjalanan pemain dimulai dari sebuah desa kecil bernama Forgehaven.

3.2 Main Story Progression

Prologue: The Awakening

Pemain diperkenalkan dengan desa, blacksmith, mining, dan sistem equipment.

Chapter 1: Verdant Depths

Pemain menemukan dungeon pertama dan mengalahkan The Rootkeeper.

Chapter 2: Ashen Depths

Pemain menemukan sumber energi api dan menghadapi Infernal Warden.

Chapter 3: Abyssal Sanctum

Pemain menemukan Arcane Core dan menghadapi The Hollow Sovereign.

Final Chapter: The Last Forge

Pemain menggabungkan empat Elemental Cores, membuat Legendary Equipment, dan menghadapi final boss.

Ending: Restoration

Pemain berhasil memulihkan Arcane Core dan mengakhiri ancaman yang mengganggu Eldoria.

---

4. CAMERA AND CHARACTER SYSTEM

4.1 Camera

Game menggunakan Third-Person Perspective.

Karakter dilihat dari belakang dengan kamera yang mengikuti pergerakan pemain.

Requirements:

- Kamera mengikuti posisi karakter.
- Kamera dapat diputar horizontal dan vertikal.
- Kamera memiliki batas sudut vertikal.
- Kamera tidak boleh menembus objek solid.
- Kamera mengikuti karakter dengan smooth interpolation.
- Kamera dapat menyesuaikan jarak pandang.
- Kamera harus tetap stabil ketika combat.

Gunakan sistem orbit camera dengan collision detection.

4.2 Character Controller

Pemain dapat:

- Berjalan.
- Berlari.
- Melompat.
- Menghindar atau dodge.
- Mengunci target musuh.
- Menyerang.
- Menggunakan skill.
- Melakukan mining.
- Berinteraksi dengan objek.

Character controller harus menggunakan state machine.

Minimum character states:

- Idle
- Walking
- Running
- Jumping
- Falling
- Attacking
- Dodging
- Mining
- Taking Damage
- Dead

4.3 Controls

Input| Action
W A S D| Movement
Mouse| Camera Rotation
Left Click| Basic Attack
Right Click| Lock-on / Aim
Space| Jump
Shift| Dodge
E| Interaction
Q| Skill
I| Inventory
C| Character Equipment
ESC| Pause Menu

Controls harus dapat diubah melalui pengaturan apabila memungkinkan.

---

5. WORLD DESIGN

5.1 Forgehaven Village

Fungsi sebagai central hub.

Fasilitas:

- Blacksmith Station
- Mining Equipment Shop
- Item Storage
- Quest NPC
- Dungeon Entrance
- Equipment Upgrade Station

Village merupakan tempat utama pemain mengelola equipment dan mempersiapkan eksplorasi.

5.2 Mining Areas

Terdapat tiga area mining utama.

Verdant Mine

- Copper
- Iron
- Coal
- Nature Crystal

Ashen Mine

- Gold
- Ember Ore
- Flame Crystal
- Obsidian

Abyssal Mine

- Arcane Ore
- Void Crystal
- Ancient Fragment
- Legendary Material

Material langka dapat ditemukan melalui eksplorasi dan hidden mining locations.

5.3 Dungeon Areas

Setiap dungeon memiliki layout, lingkungan, musuh, dan boss tersendiri.

Dungeon harus dapat dijelajahi secara bertahap.

Jangan membuat semua dungeon hanya berupa lorong lurus.

Tambahkan:

- Ruangan bercabang.
- Area mining.
- Secret room.
- Peti harta.
- Puzzle sederhana.
- Jalur menuju boss area.

---

6. MINING SYSTEM

6.1 Mining Mechanics

Pemain menggunakan pickaxe untuk menambang deposit mineral.

Setiap mineral memiliki:

- Nama.
- Rarity.
- Durability atau mining hardness.
- Required Pickaxe Level.
- Drop Quantity.
- Respawn State.

Mining dilakukan melalui interaksi dan progress action.

6.2 Mining Progression

Pickaxe memiliki beberapa tingkatan:

1. Basic Pickaxe
2. Iron Pickaxe
3. Ember Pickaxe
4. Arcane Pickaxe

Pickaxe yang lebih tinggi dapat menambang material yang sebelumnya tidak dapat dihancurkan.

6.3 Mining Requirements

- Deposit memiliki visual berbeda berdasarkan mineral.
- Pemain menerima material setelah mining selesai.
- Mining tidak boleh memberikan material tanpa batas dalam satu interaksi.
- Material masuk ke inventory.
- Deposit memiliki sistem respawn atau reset ketika dungeon dimuat ulang.

---

7. INVENTORY AND ITEM SYSTEM

Inventory menyimpan:

- Ores.
- Crystals.
- Weapons.
- Armor.
- Pickaxes.
- Consumables.
- Dungeon Keys.
- Quest Items.

Setiap item memiliki ID unik.

Item data minimal:

- ID
- Name
- Description
- Type
- Rarity
- Icon
- Stackable
- Quantity

Inventory harus mendukung:

- Item stacking.
- Item selection.
- Item usage.
- Equipment management.
- Item removal.
- Storage management.

Dungeon Key dan quest item tidak boleh hilang karena sistem item stacking atau penjualan biasa.

---

8. BLACKSMITH AND CRAFTING SYSTEM

8.1 Crafting

Blacksmith digunakan untuk mengolah mineral menjadi equipment.

Kategori crafting:

- Sword
- Greatsword
- Staff
- Bow
- Helmet
- Chest Armor
- Leg Armor
- Boots
- Pickaxe

8.2 Material Combination

Setiap material memiliki karakteristik tersendiri.

Contoh:

Material| Attribute
Iron| Physical Defense
Ember Ore| Fire Damage
Frost Crystal| Ice Resistance
Stormite| Lightning Damage
Arcane Crystal| Magic Power
Void Crystal| Critical Damage

Material yang digunakan menentukan karakteristik equipment.

8.3 Crafting Quality

Equipment memiliki kualitas:

- Common
- Uncommon
- Rare
- Epic
- Legendary

Kualitas dipengaruhi oleh resep dan material.

Untuk tahap awal, implementasikan crafting menggunakan resep tetap terlebih dahulu.

Sistem kombinasi material yang lebih kompleks dapat ditambahkan setelah sistem crafting utama stabil.

8.4 Equipment Upgrade

Pemain dapat meningkatkan equipment menggunakan material tambahan.

Setiap upgrade memiliki:

- Required Material.
- Required Currency.
- Upgrade Cost.
- Stat Improvement.

---

9. COMBAT SYSTEM

9.1 Basic Combat

Combat harus menggunakan real-time action combat.

Fitur:

- Basic Attack.
- Attack Combo.
- Heavy Attack.
- Dodge.
- Lock-on Target.
- Health System.
- Damage Calculation.
- Hit Detection.
- Enemy AI.

Serangan harus memiliki hit detection yang konsisten.

Jangan hanya menggunakan collision antara model karakter dan musuh.

Gunakan hitbox atau raycast yang sesuai dengan jenis serangan.

9.2 Weapon Types

Sword

- Balanced damage.
- Fast attack speed.
- Basic combo.

Greatsword

- High damage.
- Slow attack speed.
- Wide attack range.

Staff

- Magic damage.
- Ranged attack.
- Elemental skill.

Bow

- Ranged physical damage.
- Charged attack.
- Limited or managed ammunition.

Setiap weapon harus memiliki moveset dan karakteristik berbeda.

9.3 Elemental System

Empat elemen utama:

- Fire
- Ice
- Lightning
- Nature

Masing-masing memiliki efek berbeda.

Fire:

- Burn damage.

Ice:

- Slow effect.

Lightning:

- Chain damage.

Nature:

- Poison or regeneration effect.

Implementasikan elemental resistance pada musuh dan boss.

---

10. ARMOR AND DURABILITY SYSTEM

Armor memiliki atribut:

- Physical Defense.
- Elemental Resistance.
- Maximum Durability.
- Current Durability.

Weapon memiliki atribut:

- Attack Damage.
- Attack Speed.
- Critical Chance.
- Elemental Damage.
- Maximum Durability.
- Current Durability.

Durability berkurang ketika equipment digunakan atau menerima serangan.

Ketika durability mencapai nol, equipment mengalami penurunan performa dan harus diperbaiki di Blacksmith.

Equipment tidak boleh menghilang secara permanen ketika durability mencapai nol.

10.1 Player Stats

- Maximum HP.
- Current HP.
- Physical Attack.
- Magic Attack.
- Physical Defense.
- Elemental Resistance.
- Critical Chance.
- Movement Speed.

Stat pemain dihitung dari base attributes dan equipment yang sedang digunakan.

---

11. DUNGEON SYSTEM

11.1 Dungeon Structure

Terdapat tiga dungeon utama.

Setiap dungeon memiliki:

1. Entrance.
2. Exploration Area.
3. Enemy Encounter.
4. Mining Locations.
5. Secret Rooms.
6. Dungeon Key Location.
7. Boss Gate.
8. Boss Arena.
9. Reward Chamber.

Dungeon key harus ditemukan secara manual.

Monster tidak menjatuhkan dungeon key.

11.2 Dungeon Key Mechanics

Kunci ditempatkan pada lokasi tertentu di dalam dungeon.

Lokasi dapat berupa:

- Hidden Room.
- Ancient Altar.
- Secret Chest.
- Puzzle Room.

Pemain harus menemukan kunci sebelum dapat membuka boss gate.

Boss gate tidak boleh terbuka hanya dengan mengalahkan seluruh monster.

Ketika kunci ditemukan, sistem quest memperbarui objective.

11.3 Dungeon Progression

Dungeon 1 harus diselesaikan untuk membuka Dungeon 2.

Dungeon 2 harus diselesaikan untuk membuka Dungeon 3.

Dungeon 3 harus diselesaikan untuk membuka final chapter.

Setiap dungeon memiliki checkpoint atau mekanisme penyimpanan progres eksplorasi yang jelas.

---

12. BOSS DESIGN

Setiap dungeon memiliki boss dengan identitas, pola serangan, statistik, dan mekanik berbeda.

Boss tidak boleh hanya memiliki HP lebih besar dari musuh biasa.

12.1 Boss One: The Rootkeeper

Location: Verdant Depths.

Element: Nature.

Role: Introductory Boss.

Attack Patterns:

- Root Slam.
- Ground Shockwave.
- Root Trap.
- Short Melee Combo.

Boss Phases:

- Phase 1: Basic melee attacks.
- Phase 2: Root-based area attacks.

Reward:

- Nature Core.
- Rare Nature Materials.
- Dungeon Completion Reward.

12.2 Boss Two: Infernal Warden

Location: Ashen Depths.

Element: Fire.

Role: Intermediate Boss.

Attack Patterns:

- Flame Dash.
- Fire Wave.
- Explosive Ground Attack.
- Fire Projectile.

Boss Phases:

- Phase 1: Melee and fire attacks.
- Phase 2: Increased attack frequency and larger area attacks.

Reward:

- Ember Core.
- Rare Ember Materials.
- Dungeon Completion Reward.

12.3 Boss Three: The Hollow Sovereign

Location: Abyssal Sanctum.

Element: Arcane.

Role: Final Dungeon Boss.

Attack Patterns:

- Teleport Attack.
- Arcane Projectile.
- Multi-hit Combo.
- Summon Minions.
- Area Explosion.

Boss Phases:

- Phase 1: Standard attack rotation.
- Phase 2: Increased aggression.
- Phase 3: Enhanced elemental attacks.

Reward:

- Ancient Core.
- Legendary Crafting Materials.
- Final Chapter Access.

12.4 Boss Statistics

Setiap boss memiliki:

- Health.
- Defense.
- Attack Damage.
- Attack Range.
- Attack Cooldown.
- Movement Speed.
- Stagger Resistance.
- Phase Threshold.
- Elemental Resistance.

Gunakan angka awal yang dapat dikonfigurasi melalui data, bukan hardcoded di setiap script.

Boss attack harus mempunyai telegraph atau tanda sebelum serangan diluncurkan.

Pemain harus memiliki kesempatan menghindar atau melakukan counterattack.

Boss AI menggunakan state machine:

- Idle
- Detect Player
- Chase
- Prepare Attack
- Attack
- Recovery
- Staggered
- Phase Transition
- Dead

---

13. ENEMY SYSTEM

Enemy memiliki beberapa tipe:

- Melee Enemy.
- Ranged Enemy.
- Fast Enemy.
- Tank Enemy.
- Magic Enemy.

Setiap enemy memiliki:

- HP.
- Damage.
- Defense.
- Movement Speed.
- Attack Range.
- Detection Range.
- Attack Cooldown.
- Loot Table.

Enemy AI minimal harus dapat:

1. Mendeteksi pemain.
2. Mengejar pemain.
3. Menyerang pemain.
4. Menerima damage.
5. Mati.
6. Memberikan loot.

Enemy tidak boleh menjatuhkan Dungeon Key.

---

14. QUEST AND PROGRESSION SYSTEM

Quest system menjadi panduan pemain.

Contoh main quests:

Prologue

- Meet the Blacksmith.
- Obtain a Pickaxe.
- Collect 5 Iron Ores.
- Craft Your First Weapon.

Chapter 1

- Enter Verdant Depths.
- Collect Nature Materials.
- Find the Verdant Key.
- Defeat The Rootkeeper.

Chapter 2

- Unlock Ashen Depths.
- Obtain Ember Materials.
- Find the Ashen Key.
- Defeat Infernal Warden.

Chapter 3

- Unlock Abyssal Sanctum.
- Collect Arcane Materials.
- Find the Abyssal Key.
- Defeat The Hollow Sovereign.

Final Chapter

- Collect the Elemental Cores.
- Craft Legendary Equipment.
- Enter the Final Arena.
- Defeat the Final Boss.
- Restore the Arcane Core.

Quest progress harus disimpan.

---

15. USER INTERFACE

UI harus sederhana, jelas, dan mudah digunakan.

Required UI:

Main Menu

- New Game.
- Continue.
- Settings.
- Credits.

In-game HUD

- Player HP.
- Stamina, jika digunakan.
- Current Weapon.
- Skill Cooldown.
- Active Quest.
- Interaction Prompt.

Inventory

- Item Grid.
- Item Information.
- Quantity.
- Equipment Slots.

Character Screen

- Character Stats.
- Equipped Weapon.
- Armor Slots.
- Durability.

Crafting Screen

- Available Recipes.
- Required Materials.
- Craft Button.
- Result Preview.

Dungeon UI

- Current Dungeon.
- Dungeon Objective.
- Key Found Indicator.
- Boss Health Bar.

Pause Menu

- Resume.
- Inventory.
- Settings.
- Save and Exit.

---

16. SAVE SYSTEM

Game menggunakan IndexedDB untuk penyimpanan lokal.

Data yang wajib disimpan:

- Player Position.
- Player Stats.
- Inventory.
- Equipment.
- Equipment Durability.
- Quest Progress.
- Dungeon Unlocks.
- Boss Defeated State.
- Mining Progress.
- Currency.
- Settings.

Save harus dilakukan:

- Setelah quest penting selesai.
- Setelah boss dikalahkan.
- Setelah crafting penting.
- Ketika pemain keluar melalui menu.
- Secara berkala pada checkpoint.

Sediakan sistem backup atau versioning save data untuk mengurangi risiko kerusakan data.

---

17. TECHNICAL ARCHITECTURE

17.1 Technology Stack

Three.js

- 3D Rendering.
- Scene Management.
- Camera.
- Lighting.
- Animation Integration.

JavaScript

- Gameplay Logic.
- Combat.
- Inventory.
- Mining.
- Crafting.
- Enemy AI.
- Quest System.
- Save System.

HTML and CSS

- Menus.
- HUD.
- Inventory UI.
- Settings.

IndexedDB

- Persistent Local Save.

Rapier Physics

- Character Collision.
- Rigid Bodies.
- Physics Queries.
- Environmental Collision.

Gunakan versi library yang stabil dan konsisten selama pengembangan.

17.2 Suggested Folder Structure

arcane-forge/
│
├── index.html
├── package.json
│
├── public/
│   ├── assets/
│   │   ├── characters/
│   │   ├── enemies/
│   │   ├── bosses/
│   │   ├── weapons/
│   │   ├── armor/
│   │   ├── environment/
│   │   ├── materials/
│   │   ├── textures/
│   │   ├── animations/
│   │   └── audio/
│   │
│   └── icons/
│
├── src/
│   ├── main.js
│   │
│   ├── core/
│   │   ├── Game.js
│   │   ├── GameLoop.js
│   │   ├── SceneManager.js
│   │   ├── InputManager.js
│   │   └── AssetManager.js
│   │
│   ├── player/
│   │   ├── Player.js
│   │   ├── PlayerController.js
│   │   ├── PlayerCombat.js
│   │   └── PlayerStats.js
│   │
│   ├── camera/
│   │   └── ThirdPersonCamera.js
│   │
│   ├── systems/
│   │   ├── CombatSystem.js
│   │   ├── MiningSystem.js
│   │   ├── InventorySystem.js
│   │   ├── CraftingSystem.js
│   │   ├── EquipmentSystem.js
│   │   ├── DurabilitySystem.js
│   │   ├── QuestSystem.js
│   │   ├── DungeonSystem.js
│   │   ├── BossSystem.js
│   │   ├── EnemySystem.js
│   │   └── SaveSystem.js
│   │
│   ├── entities/
│   │   ├── enemies/
│   │   └── bosses/
│   │
│   ├── world/
│   │   ├── village/
│   │   ├── mining/
│   │   └── dungeons/
│   │
│   ├── ui/
│   │   ├── HUD.js
│   │   ├── InventoryUI.js
│   │   ├── CraftingUI.js
│   │   ├── CharacterUI.js
│   │   └── MenuUI.js
│   │
│   ├── data/
│   │   ├── items.js
│   │   ├── recipes.js
│   │   ├── enemies.js
│   │   ├── bosses.js
│   │   ├── quests.js
│   │   └── dungeons.js
│   │
│   └── utils/
│       ├── MathUtils.js
│       └── Helpers.js
│
└── styles/
    ├── main.css
    ├── hud.css
    └── menus.css

Struktur boleh berkembang sesuai kebutuhan, tetapi hindari membuat satu file besar yang berisi seluruh gameplay.

---

18. ASSET REQUIREMENTS

Semua asset visual boleh menggunakan asset bawaan AI yang tersedia selama pengembangan.

Jangan membuat asset generation sebagai penghambat development.

18.1 Asset Priority

Prioritas asset:

1. Player Character.
2. Basic Enemy.
3. Boss Characters.
4. Weapons and Armor.
5. Mining Ores.
6. Village.
7. Dungeon Environment.
8. UI Icons.
9. Visual Effects.

18.2 Asset Fallback

Jika asset belum tersedia:

- Character menggunakan capsule atau primitive model.
- Weapon menggunakan basic geometry.
- Dungeon menggunakan modular walls.
- Ore menggunakan colored crystal meshes.
- Boss menggunakan scaled primitive meshes.
- Effects menggunakan particles dan simple materials.

Setiap placeholder harus dapat diganti tanpa mengubah gameplay logic.

18.3 Asset Compatibility

Gunakan format:

- GLB/GLTF untuk model 3D.
- PNG/WebP untuk textures.
- OGG/MP3 untuk audio.
- JSON untuk data konfigurasi.

Gunakan skala, orientasi, pivot, dan naming convention yang konsisten.

---

19. DEVELOPMENT ROADMAP

Pengembangan harus dilakukan secara bertahap.

PHASE 1 — Project Foundation

Tasks:

- Setup project.
- Setup Three.js.
- Setup rendering.
- Setup game loop.
- Setup scene manager.
- Setup input manager.
- Setup basic lighting.
- Setup placeholder environment.

Deliverable:
Game dapat dijalankan di browser dengan scene 3D.

PHASE 2 — Player and Camera

Tasks:

- Implement character controller.
- Implement movement.
- Implement third-person camera.
- Implement camera collision.
- Implement jump.
- Implement dodge.
- Implement character states.

Deliverable:
Pemain dapat bergerak dan menjelajahi map 3D.

PHASE 3 — Combat Foundation

Tasks:

- Implement health system.
- Implement basic attack.
- Implement hit detection.
- Implement enemy AI.
- Implement damage calculation.
- Implement death and respawn.

Deliverable:
Pemain dapat bertarung dengan enemy.

PHASE 4 — Mining and Inventory

Tasks:

- Implement mining interaction.
- Create ore deposits.
- Implement mining progress.
- Implement item collection.
- Implement inventory.
- Implement item stacking.

Deliverable:
Pemain dapat menambang dan mengumpulkan material.

PHASE 5 — Crafting and Equipment

Tasks:

- Implement crafting recipes.
- Implement blacksmith station.
- Implement weapon equipment.
- Implement armor equipment.
- Implement player stats calculation.
- Implement durability.
- Implement repair.

Deliverable:
Material yang dikumpulkan dapat diolah menjadi equipment yang dapat digunakan.

PHASE 6 — Dungeon Foundation

Tasks:

- Create dungeon entrance.
- Create modular dungeon rooms.
- Implement enemy spawning.
- Implement dungeon exploration.
- Implement secret rooms.
- Implement key placement.
- Implement key interaction.
- Implement boss gate.

Deliverable:
Dungeon dapat dijelajahi dan boss gate hanya terbuka setelah key ditemukan.

PHASE 7 — Boss AI

Tasks:

- Create boss state machine.
- Implement boss attack patterns.
- Implement attack telegraph.
- Implement boss phases.
- Implement boss health bar.
- Implement boss rewards.
- Implement boss defeat state.

Deliverable:
Boss dapat dilawan dan memiliki mekanik berbeda.

PHASE 8 — Elemental Magic

Tasks:

- Implement elemental damage.
- Implement elemental resistance.
- Implement magic attacks.
- Implement elemental skills.
- Implement cooldown system.
- Integrate magic with equipment.

Deliverable:
Pemain dapat menggunakan sihir dan elemental equipment.

PHASE 9 — Quest and Progression

Tasks:

- Implement quest manager.
- Implement chapter progression.
- Implement dungeon unlocks.
- Implement boss completion conditions.
- Implement final objective.
- Implement ending sequence.

Deliverable:
Seluruh game memiliki alur dari prologue sampai ending.

PHASE 10 — Save System

Tasks:

- Implement IndexedDB.
- Save player data.
- Save inventory.
- Save equipment.
- Save quest progress.
- Save dungeon states.
- Implement Continue Game.

Deliverable:
Progress pemain tetap tersimpan setelah browser ditutup.

PHASE 11 — Full Content Integration

Tasks:

- Complete Forgehaven.
- Complete Verdant Depths.
- Complete Ashen Depths.
- Complete Abyssal Sanctum.
- Add all enemies.
- Add all bosses.
- Add crafting recipes.
- Add final boss.
- Add ending.

Deliverable:
Seluruh game dapat dimainkan dari awal sampai selesai.

PHASE 12 — Optimization and Polish

Tasks:

- Improve lighting.
- Improve materials.
- Add animations.
- Add sound effects.
- Add music.
- Improve UI.
- Improve visual effects.
- Optimize asset loading.
- Optimize draw calls.
- Test performance.

Deliverable:
Game stabil dan siap dipublikasikan.

---

20. TESTING AND ACCEPTANCE CRITERIA

Game belum dianggap selesai hanya karena dapat dibuka di browser.

Setiap sistem harus melewati pengujian.

Player

- [ ] Character movement berfungsi.
- [ ] Camera mengikuti pemain.
- [ ] Camera tidak menembus dinding.
- [ ] Jump dan dodge berfungsi.
- [ ] Character state tidak saling bertabrakan.

Combat

- [ ] Damage terhitung dengan benar.
- [ ] Enemy dapat mendeteksi pemain.
- [ ] Enemy dapat menyerang.
- [ ] Player dapat menerima damage.
- [ ] Enemy dapat dikalahkan.

Mining

- [ ] Mineral dapat ditambang.
- [ ] Material masuk inventory.
- [ ] Required pickaxe diperiksa.
- [ ] Mining tidak dapat dieksploitasi.

Crafting

- [ ] Resep dapat dibuat.
- [ ] Material berkurang setelah crafting.
- [ ] Equipment dapat dipasang.
- [ ] Stat pemain berubah sesuai equipment.
- [ ] Durability berfungsi.

Dungeon

- [ ] Semua dungeon dapat dimasuki.
- [ ] Kunci ditemukan melalui eksplorasi.
- [ ] Enemy tidak menjatuhkan dungeon key.
- [ ] Boss gate terkunci tanpa key.
- [ ] Boss arena dapat dimasuki.

Boss

- [ ] Setiap boss memiliki pola berbeda.
- [ ] Attack telegraph berfungsi.
- [ ] Boss memiliki beberapa phase.
- [ ] Boss dapat menerima damage.
- [ ] Boss dapat dikalahkan.
- [ ] Reward diberikan satu kali sesuai progres.

Progression

- [ ] Dungeon pertama membuka dungeon kedua.
- [ ] Dungeon kedua membuka dungeon ketiga.
- [ ] Elemental Cores dapat dikumpulkan.
- [ ] Legendary Equipment dapat dibuat.
- [ ] Final boss dapat dikalahkan.
- [ ] Ending dapat dicapai.

Save

- [ ] Save data tersimpan.
- [ ] Continue Game berfungsi.
- [ ] Inventory tidak hilang.
- [ ] Quest progress tersimpan.
- [ ] Boss completion tersimpan.
- [ ] Tidak ada duplicate reward setelah reload.

---

21. PERFORMANCE REQUIREMENTS

Target awal adalah perangkat desktop kelas rendah hingga menengah.

Prioritas optimasi:

- Gunakan low-poly assets.
- Batasi jumlah real-time lights.
- Gunakan instanced meshes untuk objek berulang.
- Hindari model dengan polygon berlebihan.
- Gunakan texture resolution yang wajar.
- Terapkan frustum culling.
- Hindari update object yang tidak diperlukan.
- Batasi jumlah enemy aktif.
- Load asset sesuai kebutuhan area.
- Hindari memuat seluruh dungeon sekaligus.

Target performa awal: 30 FPS atau lebih pada perangkat pengujian yang disepakati.

Jangan mengorbankan kestabilan gameplay demi efek visual.

---

22. DEVELOPMENT RULES FOR AI CODING AGENT

AI coding agent bertugas sebagai:

Senior Game Developer, Technical Game Designer, Three.js Specialist, and Software Architect.

AI harus:

1. Membaca PRD sebelum memulai implementasi.
2. Membuat development plan yang terukur.
3. Mengerjakan sistem secara bertahap.
4. Menyelesaikan satu phase sebelum berpindah ke phase berikutnya.
5. Menguji setiap fitur setelah implementasi.
6. Memastikan seluruh sistem terintegrasi.
7. Menjaga struktur kode modular.
8. Menghindari duplikasi kode.
9. Menggunakan konfigurasi data untuk stat, resep, dan pola boss.
10. Memberikan dokumentasi singkat pada sistem penting.
11. Menggunakan placeholder jika asset final belum tersedia.
12. Tidak menghapus fitur yang sudah berfungsi tanpa alasan teknis.
13. Memperbaiki bug sebelum menambahkan fitur baru.
14. Memperbarui checklist development setelah setiap phase.
15. Memastikan game tetap dapat dijalankan setelah perubahan kode.

22.1 Proactive Development

AI tidak boleh hanya menunggu instruksi untuk setiap kekurangan.

Jika menemukan:

- Mekanik yang belum lengkap.
- Sistem yang saling bertentangan.
- Bug pada progression.
- Eksploitasi gameplay.
- UI yang membingungkan.
- Performa yang buruk.
- Sistem yang dibutuhkan tetapi belum tercantum.

AI harus mengidentifikasi masalah, menjelaskan dampaknya, dan memberikan solusi yang sesuai.

AI boleh mengusulkan fitur tambahan, tetapi tidak boleh memperluas scope secara sepihak sebelum fitur inti selesai.

22.2 Code Quality

- Pisahkan gameplay logic dari UI.
- Pisahkan data konfigurasi dari implementasi.
- Gunakan reusable components.
- Hindari hardcoded values jika seharusnya configurable.
- Gunakan consistent naming.
- Tangani error saat asset gagal dimuat.
- Hindari global variables yang tidak diperlukan.
- Pastikan semua event listener dikelola dengan benar.
- Gunakan delta time untuk pergerakan dan animasi gameplay.
- Pastikan sistem save memiliki data versioning.

---

23. FINAL DELIVERABLES

Hasil akhir harus berupa game website yang memiliki:

1. Third-person 3D character controller.
2. Functional camera system.
3. Real-time combat.
4. Enemy AI.
5. Mining system.
6. Inventory.
7. Crafting.
8. Weapon and armor equipment.
9. Durability and repair.
10. Elemental magic.
11. Three explorable dungeons.
12. Three unique dungeon bosses.
13. Manual dungeon key discovery.
14. Quest and progression system.
15. Local save system.
16. Legendary equipment crafting.
17. Final boss encounter.
18. Complete ending.
19. Main menu and settings.
20. Browser-compatible build.

FINAL DEFINITION OF DONE

ARCANE FORGE dianggap selesai ketika pemain dapat:

Memulai permainan → Menjelajahi Forgehaven → Menambang material → Membuat equipment → Memasuki dungeon pertama → Menemukan kunci → Mengalahkan boss pertama → Membuka dungeon kedua → Mengulangi progression → Menyelesaikan dungeon ketiga → Membuat Legendary Equipment → Mengalahkan final boss → Melihat ending → Menyimpan progress permainan.

Semua alur tersebut harus dapat dijalankan tanpa intervensi developer atau penggunaan console command.

FINAL PRIORITY: A COMPLETE AND PLAYABLE GAME WITH SIMPLE VISUALS IS MORE VALUABLE THAN A BEAUTIFUL GAME WITH INCOMPLETE GAMEPLAY.
