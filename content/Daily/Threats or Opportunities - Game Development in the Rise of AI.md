---
title: "Threats or Opportunities? Game Development in the Rise of AI"
date: 2026-12-19
description: "Catatan acara IGGI x MongoDB (Bahasa Indonesia & terjemahan English) mengenai RAG AI game assistant, alur kerja studio dengan AI, kebijakan Steam, strategi anti-cloning, dan peran Technical Designer."
tags:
  - gamedev
  - ai
  - event-notes
  - iggi
  - mongodb
  - rag
  - industry-insight
---

> [!info] Bahasa / Language
> Catatan ini tersedia dalam **Bahasa Indonesia** dan **English** (terjemahan langsung dari versi Bahasa Indonesia).
> - Langsung ke bagian: [🇮🇩 Bahasa Indonesia](#bahasa-indonesia) | [🇺🇸 English](#english)

---

## Bahasa Indonesia

> [!summary] TL;DR
> Acara **IGGI x MongoDB** membahas bagaimana AI memengaruhi pengembangan game saat ini: mulai dari pemanfaatan teknis (seperti membangun *AI game assistant* berbasis RAG dengan MongoDB dan mempercepat *prototyping*), menjaga kredibilitas studio serta aturan Steam, strategi menghadapi *game cloning* dan gelembung *AI slop*, hingga pergeseran posisi *entry-level* dan munculnya peran *Technical Designer*.

### Informasi Acara
- **Penyelenggara:** IGGI dan MongoDB
- **Tanggal:** Sabtu, 19 Desember 2026
- **Talkshow 1:** *Building AI-Powered Gaming Assistants with MongoDB* — **Ajat Darojat** (MongoDB)
- **Talkshow 2:** *Human in the Loop: How to Utilize AI without Losing Taste* — **Andi Suryawan** (Outmind Studio)
- **Panel Discussion:** *AI Survival Playbook: Surviving in the Wave of AI-Made Games*
  - **Kevin Sutrisno** (Fat Raccoon Games)
  - **Syahla Tameera / Kak Lala** (Toge Productions)
  - **Wafi Harowa** (Vice President @ IGGI) sebagai Moderator

### Talkshow 1: Building AI-Powered Gaming Assistants with MongoDB
**Pembicara:** Ajat Darojat (MongoDB)

Membahas penggunaan **RAG (*Retrieval-Augmented Generation*)** untuk membangun fitur *AI game assistant* di dalam game:

```text
[Pertanyaan Pemain]
        │
        ▼
  [Orchestrator] ◄── 1. Vector Database di MongoDB (Knowledge & Konteks Game via Embedding Model)
        │        ◄── 2. Database / Backend Game API (Progresi Pemain)
        ▼
      [LLM] ──► Jawaban Akurat (Tidak Halusinasi & Sesuai Konteks)
```

- Sebelum pertanyaan pemain diberikan ke LLM, *knowledge* dan *context* dari game yang dibuat dimuat terlebih dahulu dan diubah menjadi *vector database* di MongoDB menggunakan *embedding model*.
- Jika ada data progresi dari setiap pemain, data tersebut diambil melalui *database* atau *backend game API*.
- Kedua sumber data tersebut diolah oleh *orchestrator* untuk dikirimkan ke LLM, sehingga jawaban yang diterima pemain tetap akurat, tidak halusinasi, dan tidak keluar dari konteks game.

![[Screenshot from 2026-12-19 22-39-26.webp|Sesi Talkshow Ajat Darojat (MongoDB), Q&A peserta, dan Panel Discussion|480]]

### Talkshow 2: Human in the Loop — Memanfaatkan AI Tanpa Kehilangan Taste
**Pembicara:** Andi Suryawan (Outmind Studio)

- Saat ini studio gamenya sudah menggunakan AI secara intensif, mulai dari *programming* hingga *art*, dengan fokus pada pasar game *mobile*.
- Dengan alur kerja tersebut, studionya mampu membuat **30 prototipe game dalam 2 hari**. Namun dari 30 prototipe itu, hanya **1** yang dilirik oleh *publisher*.
- Pengembangan game dibagi menjadi 4 divisi atau sesi:
  1. **Mechanics:** Terkait sistem dan fitur game.
  2. **Art:** Aset 2D maupun 3D.
  3. **Unit Testing** *(masih perlu verifikasi ulang — detail spesifik dari catatan awal belum pasti)*.
  4. **Debugging** *(masih perlu verifikasi ulang — detail spesifik dari catatan awal belum pasti)*.
- Game yang dibuat tidak boleh asal jadi seperti *"AI slop"*—harus ada *twist* agar game lebih menonjol (*stand out*) dibanding game lainnya.
- Penggunaan AI tidak boleh menjadi alasan untuk malas belajar; tetap harus terus belajar dengan pembagian waktu **5 jam untuk eksekusi, sisanya untuk belajar**.

### Panel Discussion: AI Survival Playbook — Bertahan di Gelombang Game Buatan AI
**Panelis:** Kevin Sutrisno (Fat Raccoon Games), Syahla Tameera / Kak Lala (Toge Productions) | **Moderator:** Wafi Harowa (VP @ IGGI)

![[Screenshot from 2026-12-19 22-38-50.webp|Panel Discussion bersama Kevin Sutrisno, Syahla Tameera (Kak Lala), dan Wafi Harowa|480]]

#### 1. AI Assist dalam Pengembangan & Reputasi Studio
- **Fat Raccoon Games** juga menggunakan AI *assist* dalam pengembangan game, tetapi mayoritas hanya pada bagian *programming* dan bukan di bagian *art*.
- Terkait perbandingan kasus **Slotbound** dan **Bigwalk**, Kak Lala menjelaskan bahwa *backlash* terhadap *Bigwalk* tidak hanya dipicu oleh gamenya saja, melainkan juga oleh developer-nya sendiri yang menjadi alasan mengapa game dengan AI seperti *Bigwalk* mendapat *backlash* sementara *Slotbound* tidak.
- Karena itu, penting bagi studio untuk memiliki **visi dan misi yang jelas** agar dapat membangun *fanbase* yang sejalan.

#### 2. Cloning Game, Ketentuan Steam & Strategi Marketing
- **Menjaga Kredibilitas & Kepatuhan Steam (Fat Raccoon Games):** Meski banyak game AI bermunculan, Fat Raccoon tetap menjaga *branding* agar kredibel dengan tidak menggunakan *AI art*. Selain itu, publikasi di Steam mengikuti ketentuan Steam: penggunaan AI di *game programming* tergolong aman, sedangkan penggunaan *AI art* mewajibkan pencantuman *disclosure* pada bagian deskripsi game di Steam.
- **Strategi Rilis Demo & Jendela Waktu (Kak Lala / Toge Productions):** Dalam *marketing* game, kita harus bermain cermat: rilis demo di Steam cukup sekitar **30%** saja agar game tidak mudah di-*clone*, serta targetkan rilis penuh maksimal **6 bulan** setelah demo keluar di tengah era membanjirnya game AI saat ini.
- **Gelembung *AI Slop* (Kevin Sutrisno):** Terlihat pola *bubble* pada game *AI slop* yang bermunculan. Di awal memang bisa menghasilkan banyak uang dengan cepat, tetapi lama-kelamaan pasar akan jenuh (*saturated*) dan gelembungnya akan pecah.
- **Narasi sebagai Pembeda & Kekuatan Marketing (Kak Lala):** Jangan hanya membuat game generik yang mudah di-*clone* oleh AI. Salah satu elemen yang tidak bisa ditiru oleh AI adalah **story/narasi** game yang membuatnya lebih relevan dan dekat (*relate*) dengan pemain. Dan ingat: ***"Marketing is multiplier."***

### Sesi Networking: Pergeseran Peran & Realita Industri
- Rata-rata pelaku industri saat ini sudah menggunakan AI sebagai asisten, terutama pada bagian implementasi *game programming* dan pembuatan *prototyping*.
- Salah satu dampaknya, posisi *entry-level* kini semakin sulit masuk ke industri karena pekerjaan dasar dapat digantikan oleh AI yang lebih murah.
- Sebaliknya, *game designer* tradisional tidak lagi sekadar mendesain untuk tim, melainkan juga harus mampu menyusun [[Game Design Document|GDD]] yang benar-benar dipahami oleh AI dan dieksekusi sesuai desain yang dibuat—peran ini disebut **Technical Designer**.
- Ke depannya, belum ada yang tahu bagaimana perkembangan AI akan kembali mengubah industri, termasuk apakah profesi *game dev* akan menjadi usang (*obsolete*) atau tidak. Mau tidak mau, langkah terbaik saat ini adalah **segera membuat dan merilis game kita secepat mungkin**.

![[Screenshot from 2026-12-19 22-38-08.webp|Dokumentasi peserta, foto bersama, dan sesi networking acara IGGI x MongoDB|480]]

### Refleksi Pribadi
> [!note] Catatan Pribadi
> - AI sangat membantu mempercepat eksekusi (seperti *prototyping* dan *programming*), tetapi kualitas akhir tetap ditentukan oleh *taste*, *twist* desain, dan narasi yang kuat agar tidak berakhir menjadi *AI slop*.
> - Menjaga transparansi dan kredibilitas (termasuk keputusan tidak memakai *AI art* untuk rilis komersial) serta memahami aturan platform seperti Steam penting untuk membangun *fanbase* jangka panjang.
> - Kemampuan teknis seperti arsitektur RAG (MongoDB Vector Search + Backend API) dan menulis GDD yang presisi ala *Technical Designer* menjadi bekal krusial agar tetap relevan—sembari tetap disiplin merilis game nyata tanpa menunda terlalu lama.

---

## English

> [!summary] TL;DR
> The **IGGI x MongoDB** event discussed how AI is reshaping game development today: from technical implementation (such as building RAG-based AI game assistants with MongoDB and accelerating prototyping), maintaining studio credibility and complying with Steam policies, strategies to counter game cloning and the AI slop bubble, to tightening entry-level opportunities and the rise of the *Technical Designer* role.

### Event Information
- **Organizers:** IGGI and MongoDB
- **Date:** Saturday, 19 December 2026
- **Talkshow 1:** *Building AI-Powered Gaming Assistants with MongoDB* — **Ajat Darojat** (MongoDB)
- **Talkshow 2:** *Human in the Loop: How to Utilize AI without Losing Taste* — **Andi Suryawan** (Outmind Studio)
- **Panel Discussion:** *AI Survival Playbook: Surviving in the Wave of AI-Made Games*
  - **Kevin Sutrisno** (Fat Raccoon Games)
  - **Syahla Tameera / Kak Lala** (Toge Productions)
  - **Wafi Harowa** (Vice President @ IGGI) as Moderator

### Talkshow 1: Building AI-Powered Gaming Assistants with MongoDB
**Speaker:** Ajat Darojat (MongoDB)

Covered the use of **RAG (Retrieval-Augmented Generation)** to build an in-game AI game assistant feature:

```text
[Player Question]
        │
        ▼
  [Orchestrator] ◄── 1. Vector Database in MongoDB (Game Knowledge & Context via Embedding Model)
        │        ◄── 2. Database / Game Backend API (Player Progression)
        ▼
      [LLM] ──► Accurate Answer (No Hallucination & In-Context)
```

- Before a player's question is sent to the LLM, the game's knowledge and context are loaded first and converted into a vector database in MongoDB using an embedding model.
- Whenever there is per-player progression data, it is retrieved through the database or game backend API.
- Both sources are processed by an orchestrator before being passed to the LLM, ensuring the answer delivered to the player stays accurate, free of hallucinations, and within context.

![[Screenshot from 2026-12-19 22-39-26.webp|Ajat Darojat (MongoDB) Talkshow Q&A, audience Q&A, and Panel Discussion|480]]

### Talkshow 2: Human in the Loop — How to Utilize AI without Losing Taste
**Speaker:** Andi Suryawan (Outmind Studio)

- His game studio already uses AI heavily, from programming to art, with a focus on the mobile game market.
- With this workflow, the studio can build **30 game prototypes in 2 days**. However, out of those 30 prototypes, only **1** catches a publisher's attention.
- Game development is split into 4 divisions or sessions:
  1. **Mechanics:** Game systems and features.
  2. **Art:** 2D and 3D assets.
  3. **Unit Testing** *(needs verification — exact detail from initial raw notes was uncertain)*.
  4. **Debugging** *(needs verification — exact detail from initial raw notes was uncertain)*.
- Games built with AI must not end up as generic *"AI slop"*—there must be a twist so the game stands out compared to others.
- Using AI should not be an excuse to stop learning; we must keep learning with a split of **5 hours for execution, and the remaining time for learning**.

### Panel Discussion: AI Survival Playbook — Surviving in the Wave of AI-Made Games
**Panelists:** Kevin Sutrisno (Fat Raccoon Games), Syahla Tameera / Kak Lala (Toge Productions) | **Moderator:** Wafi Harowa (VP @ IGGI)

![[Screenshot from 2026-12-19 22-38-50.webp|Panel Discussion with Kevin Sutrisno, Syahla Tameera (Kak Lala), and Wafi Harowa|480]]

#### 1. AI Assist in Development & Studio Reputation
- **Fat Raccoon Games** also uses AI assist in game development, mostly on the programming side rather than art.
- Regarding the comparison between **Slotbound** and **Bigwalk**, Kak Lala explained that the backlash against *Bigwalk* was not caused solely by the game itself—the developer was also a factor in why an AI-involved game like *Bigwalk* received backlash while *Slotbound* did not.
- Because of that, it is important for a studio to have a **clear vision and mission** so it attracts a fanbase aligned with its values.

#### 2. Game Cloning, Steam Rules & Marketing Strategy
- **Maintaining Credibility & Steam Compliance (Fat Raccoon Games):** Despite the influx of AI games, Fat Raccoon protects its branding and credibility by not using AI art. Publishing on Steam also follows Steam's guidelines: using AI in game programming is safe, whereas using AI art requires explicit disclosure in the game's Steam description.
- **Demo Release & Release Window Strategy (Kak Lala / Toge Productions):** When marketing a game, studios need to play smart: release only around **30%** of the game as a Steam demo so it cannot be easily cloned, and aim to release the full game within **6 months** after the demo drops amid today's flood of AI-made games.
- **The AI Slop Bubble (Kevin Sutrisno):** There is a visible bubble pattern in newly released AI slop games. Early on they can generate a lot of money, but over time the market becomes saturated and the bubble will burst.
- **Narrative as a Differentiator & Marketing Power (Kak Lala):** Avoid making generic games that AI can easily clone. One element AI cannot replicate is a game's **story/narrative** that makes players feel a deeper personal connection (*relate*). And remember: ***"Marketing is a multiplier."***

### Networking Session: Role Shifts & Industry Reality
- Most industry practitioners already use AI as an assistant, especially for game programming implementation and prototyping.
- One consequence is that entry-level roles are now much harder to break into because basic tasks can be replaced by cheaper AI.
- Conversely, traditional game designers no longer just design for human teams—they must also craft a [[Game Design Document|GDD]] that AI can genuinely understand and execute faithfully to the intended design; this role is called a **Technical Designer**.
- Looking ahead, nobody knows how future AI advancements will reshape the industry again, or whether game development itself could become obsolete. Either way, the most practical move right now is to **build and release our games as soon as possible**.

![[Screenshot from 2026-12-19 22-38-08.webp|IGGI x MongoDB event attendees, group photo, and networking session|480]]

### Personal Reflections
> [!note] Personal Notes
> - AI helps accelerate execution (such as prototyping and programming), yet final quality still hinges on creative taste, a distinct design twist, and strong narrative so the project does not become AI slop.
> - Maintaining transparency and credibility (including avoiding AI art for commercial releases) while understanding platform rules like Steam's policies is essential for building a lasting fanbase.
> - Technical skills like RAG architecture (MongoDB Vector Search + Backend API) and writing precise GDDs like a Technical Designer are crucial to staying relevant—alongside the discipline to actually ship finished games without delaying too long.
