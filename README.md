📌 Project Overview

Repositori ini berisi script latihan mata kuliah Artificial Intelligence yang mengimplementasikan sistem NavMesh Pathfinding pada project 2D menggunakan Unity.
Project ini mendemonstrasikan bagaimana sebuah karakter (agent) dapat bergerak secara otomatis menuju target dengan mempertimbangkan rintangan (obstacle) di dalam scene.
✅ Status: Implementasi NavMesh Pathfinding pada lingkungan 2D telah berhasil dijalankan.

🎮 Scene Components
Beberapa komponen utama dalam project ini:
1. Agent (Player / NPC) → Karakter yang bergerak mengikuti jalur hasil perhitungan NavMesh.
2. Target → Titik tujuan yang ingin dicapai oleh agent.
3. Obstacle → Objek penghalang yang memengaruhi jalur pergerakan.
4. NavMesh Surface (2D) → Area yang dapat dilalui oleh agent.

⚙️ How It Works
1. NavMesh Baking (2D Setup)
Area yang dapat dilalui ditentukan menggunakan NavMesh Surface yang disesuaikan untuk mode 2D.
2. Agent Configuration
Agent menggunakan komponen NavMesh Agent yang dikonfigurasi agar sesuai dengan pergerakan 2D (misalnya mematikan rotasi otomatis dan menyesuaikan sumbu gerak).
3. Path Calculation
Ketika target ditentukan, sistem secara otomatis menghitung jalur terpendek yang dapat dilalui agent berdasarkan NavMesh yang telah di-bake.
4. Obstacle Avoidance
Jika terdapat rintangan, agent akan mencari jalur alternatif tanpa menabrak obstacle tersebut.
5. Real-Time Navigation
Agent akan terus memperbarui jalurnya jika posisi target berubah selama permainan berlangsung.

🧠 AI Concept Applied
Project ini menerapkan konsep :
1. Pathfinding berbasis NavMesh
2. Shortest path calculation
3. Obstacle avoidance
4. Real-time navigation decision
