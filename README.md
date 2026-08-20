# Creator-home
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>Creator</title>

  <link rel="stylesheet" href="style.css">
</head>

<body>

<div class="app">

  <!-- HEADER -->
  <header class="header">

    <div class="brand">
      <div class="logo">C</div>

      <div>
        <h1>Creator</h1>
        <span>Creative Core</span>
      </div>
    </div>

    <button class="menu" onclick="openSettings()">⋮</button>

  </header>


  <!-- HOME -->
  <main id="home" class="page active">

    <section class="hero">

      <p class="small">WELCOME TO</p>

      <h2>
        Create.<br>
        Imagine.<br>
        <span>Share.</span>
      </h2>

      <p class="description">
        One creative workspace for your ideas,
        designs, writing, music, video and 3D creation.
      </p>

      <button class="primary" onclick="showPage('creator')">
        + Start Creating
      </button>

    </section>


    <section class="section">

      <h3>Creative Tools</h3>

      <div class="grid">

        <div class="card" onclick="showPage('art')">
          <div class="icon">🎨</div>
          <h4>Art & Design</h4>
          <p>Create visual concepts</p>
        </div>

        <div class="card" onclick="showPage('writing')">
          <div class="icon">✍️</div>
          <h4>Writing</h4>
          <p>Stories and ideas</p>
        </div>

        <div class="card" onclick="showPage('music')">
          <div class="icon">🎵</div>
          <h4>Music</h4>
          <p>Create sounds</p>
        </div>

        <div class="card" onclick="showPage('video')">
          <div class="icon">🎬</div>
          <h4>Video</h4>
          <p>Create videos</p>
        </div>

        <div class="card" onclick="showPage('3d')">
          <div class="icon">🧊</div>
          <h4>3D Creator</h4>
          <p>Build 3D concepts</p>
        </div>

        <div class="card" onclick="showPage('ai')">
          <div class="icon">✨</div>
          <h4>Creator AI</h4>
          <p>AI creative assistant</p>
        </div>

      </div>

    </section>

  </main>


  <!-- CREATOR -->
  <section id="creator" class="page">

    <div class="pageHeader">
      <button onclick="showPage('home')">←</button>
      <h2>+ Creator</h2>
    </div>

    <div class="creatorBox">

      <div class="bigIcon">＋</div>

      <h2>Create Something New</h2>

      <p>
        Choose a creative project and start building.
      </p>

      <button class="primary" onclick="createProject()">
        Create Project
      </button>

    </div>

  </section>


  <!-- AI -->
  <section id="ai" class="page">

    <div class="pageHeader">
      <button onclick="showPage('home')">←</button>
      <h2>✨ Creator AI</h2>
    </div>

    <div id="chat" class="chat">

      <div class="message ai">
        👋 Hello! I'm Creator AI.<br>
        What would you like to create?
      </div>

    </div>

    <div class="aiInput">

      <input
        id="prompt"
        type="text"
        placeholder="Ask Creator AI..."
      >

      <button onclick="sendAI()">➤</button>

    </div>

  </section>


  <!-- ART -->
  <section id="art" class="page toolPage">

    <div class="pageHeader">
      <button onclick="showPage('home')">←</button>
      <h2>🎨 Art & Design</h2>
    </div>

    <div class="toolHero">
      <div>🎨</div>
      <h2>Creative Design Studio</h2>
      <p>Create logos, artwork and visual concepts.</p>
      <button class="primary" onclick="createProject()">
        Start Design
      </button>
    </div>

  </section>


  <!-- WRITING -->
  <section id="writing" class="page toolPage">

    <div class="pageHeader">
      <button onclick="showPage('home')">←</button>
      <h2>✍️ Writing</h2>
    </div>

    <textarea
      id="writingBox"
      placeholder="Start writing your idea..."
    ></textarea>

    <button class="primary" onclick="saveWriting()">
      Save Writing
    </button>

  </section>


  <!-- MUSIC -->
  <section id="music" class="page toolPage">

    <div class="pageHeader">
      <button onclick="showPage('home')">←</button>
      <h2>🎵 Music</h2>
    </div>

    <div class="toolHero">

      <div>🎧</div>

      <h2>Music Creator</h2>

      <p>
        Create your next music concept.
      </p>

      <button class="primary" onclick="createProject()">
        Create Music
      </button>

    </div>

  </section>


  <!-- VIDEO -->
  <section id="video" class="page toolPage">

    <div class="pageHeader">
      <button onclick="showPage('home')">←</button>
      <h2>🎬 Video</h2>
    </div>

    <div class="toolHero">

      <div>🎥</div>

      <h2>Video Creator</h2>

      <p>
        Plan and create your next video.
      </p>

      <button class="primary" onclick="createProject()">
        Create Video
      </button>

    </div>

  </section>


  <!-- 3D -->
  <section id="3d" class="page toolPage">

    <div class="pageHeader">
      <button onclick="showPage('home')">←</button>
      <h2>🧊 3D Creator</h2>
    </div>

    <div class="toolHero">

      <div>🧊</div>

      <h2>3D Creative Studio</h2>

      <p>
        Build 3D concepts and creative scenes.
      </p>

      <button class="primary" onclick="createProject()">
        Start 3D Project
      </button>

    </div>

  </section>


  <!-- PROFILE -->
  <section id="profile" class="page">

    <div class="pageHeader">
      <button onclick="showPage('home')">←</button>
      <h2>Profile</h2>
    </div>

    <div class="profile">

      <div class="avatar">C</div>

      <h2>Creator</h2>

      <p>@creator</p>

      <button class="secondary">
        Edit Profile
      </button>

    </div>

  </section>


  <!-- BOTTOM NAV -->
  <nav class="bottomNav">

    <button onclick="showPage('home')" class="navItem activeNav">
      <span>⌂</span>
      Home
    </button>

    <button onclick="showPage('creator')" class="navItem">
      <span>＋</span>
      Creator
    </button>

    <button onclick="showPage('ai')" class="navItem">
      <span>✨</span>
      AI
    </button>

    <button onclick="showPage('profile')" class="navItem">
      <span>●</span>
      Profile
    </button>

  </nav>

</div>

<script src="script.js"></script>

</body>
</html>
_____________style.css___________
*{
  margin:0;
  padding:0;
  box-sizing:border-box;
  font-family:Arial,sans-serif;
}

body{
  background:#050814;
  color:white;
  min-height:100vh;
}

.app{
  width:100%;
  max-width:600px;
  margin:auto;
  min-height:100vh;
  padding-bottom:90px;

  background:
  radial-gradient(
    circle at top,
    #17255c 0,
    #050814 42%
  );
}

/* HEADER */

.header{
  height:80px;
  padding:15px 20px;

  display:flex;
  align-items:center;
  justify-content:space-between;
}

.brand{
  display:flex;
  align-items:center;
  gap:12px;
}

.logo{
  width:48px;
  height:48px;

  display:grid;
  place-items:center;

  border-radius:16px;

  font-size:25px;
  font-weight:bold;

  background:
  linear-gradient(
    135deg,
    #675cff,
    #00d9ff
  );

  box-shadow:0 0 25px #315cff;
}

.brand h1{
  font-size:24px;
}

.brand span{
  color:#8290b5;
  font-size:12px;
}

.menu{
  background:none;
  border:0;
  color:white;
  font-size:28px;
}

/* PAGES */

.page{
  display:none;
  padding:20px;
}

.page.active{
  display:block;
}

/* HERO */

.hero{
  padding:30px 0;
}

.small{
  color:#5ddcff;
  font-size:12px;
  letter-spacing:3px;
}

.hero h2{
  margin-top:12px;
  font-size:48px;
  line-height:1;
}

.hero h2 span{
  color:#62dcff;
}

.description{
  color:#9da8c2;
  line-height:1.6;
  margin:20px 0;
}

/* BUTTON */

.primary{
  border:0;
  border-radius:14px;

  padding:14px 20px;

  color:white;
  font-weight:bold;

  background:
  linear-gradient(
    135deg,
    #5d5cff,
    #00cfff
  );

  cursor:pointer;

  box-shadow:
  0 8px 25px #182d70;
}

.secondary{
  padding:12px 20px;

  border:1px solid #354568;
  border-radius:12px;

  background:#11182c;
  color:white;
}

/* GRID */

.section h3{
  margin-bottom:15px;
}

.grid{
  display:grid;
  grid-template-columns:
    repeat(2,1fr);

  gap:14px;
}

.card{
  min-height:150px;

  padding:18px;

  border-radius:20px;

  background:#0d1428;

  border:1px solid #202f51;

  transition:.25s;

  cursor:pointer;
}

.card:hover{
  transform:translateY(-5px);

  border-color:#4bdcff;

  box-shadow:
    0 10px 30px #102c54;
}

.icon{
  font-size:35px;
  margin-bottom:20px;
}

.card h4{
  font-size:16px;
}

.card p{
  margin-top:7px;
  color:#7f8aa5;
  font-size:12px;
}

/* PAGE HEADER */

.pageHeader{
  display:flex;
  align-items:center;
  gap:15px;

  margin-bottom:30px;
}

.pageHeader button{
  width:40px;
  height:40px;

  border:1px solid #273858;
  border-radius:12px;

  background:#10182c;
  color:white;

  font-size:20px;
}

/* CREATOR */

.creatorBox,
.toolHero{
  text-align:center;

  padding:50px 20px;

  border-radius:25px;

  background:#0d1428;
  border:1px solid #253555;
}

.bigIcon{
  width:80px;
  height:80px;

  margin:auto;
  margin-bottom:20px;

  display:grid;
  place-items:center;

  border-radius:25px;

  font-size:45px;

  background:
  linear-gradient(
    135deg,
    #5d5cff,
    #00d9ff
  );
}

.toolHero > div{
  font-size:60px;
  margin-bottom:20px;
}

.toolHero p,
.creatorBox p{
  color:#8995b0;
  margin:15px 0 25px;
}

/* AI */

.chat{
  min-height:400px;
}

.message{
  max-width:85%;

  padding:15px;

  margin-bottom:12px;

  border-radius:18px;

  line-height:1.5;
}

.message.ai{
  background:#101a32;
  border:1px solid #263a60;
}

.message.user{
  margin-left:auto;

  background:
  linear-gradient(
    135deg,
    #4c55e9,
    #008fd1
  );
}

.aiInput{
  display:flex;
  gap:8px;

  padding:8px;

  border-radius:18px;

  background:#10172a;
  border:1px solid #273653;
}

.aiInput input{
  flex:1;

  padding:12px;

  outline:none;
  border:0;

  background:transparent;
  color:white;
}

.aiInput button{
  width:45px;

  border:0;
  border-radius:13px;

  background:#54d8ff;
}

/* WRITING */

textarea{
  width:100%;
  height:350px;

  resize:none;

  padding:18px;

  border-radius:18px;

  background:#0d1428;
  border:1px solid #273858;

  color:white;

  outline:none;

  margin-bottom:15px;
}

/* PROFILE */

.profile{
  text-align:center;

  padding:40px 20px;

  background:#0d1428;

  border-radius:25px;
}

.avatar{
  width:100px;
  height:100px;

  margin:auto;
  margin-bottom:15px;

  display:grid;
  place-items:center;

  border-radius:50%;

  font-size:40px;
  font-weight:bold;

  background:
  linear-gradient(
    135deg,
    #5d5cff,
    #00d9ff
  );
}

.profile p{
  color:#8792ad;
  margin:7px 0 20px;
}

/* BOTTOM NAV */

.bottomNav{
  position:fixed;

  bottom:12px;
  left:50%;

  transform:translateX(-50%);

  width:min(
    calc(100% - 25px),
    560px
  );

  padding:10px;

  display:flex;
  justify-content:space-around;

  border-radius:22px;

  background:
  rgba(15,22,42,.95);

  border:1px solid #293959;

  backdrop-filter:blur(15px);

  z-index:100;
}

.navItem{
  border:0;
  background:none;

  color:#7d89a6;

  font-size:11px;

  cursor:pointer;
}

.navItem span{
  display:block;
  font-size:20px;
  margin-bottom:3px;
}

.activeNav{
  color:#5bdcff;
}
_____________script.js_____________
function showPage(page){

  document.querySelectorAll(".page")
    .forEach(p => {
      p.classList.remove("active");
    });

  const selected =
    document.getElementById(page);

  if(selected){
    selected.classList.add("active");
  }

  window.scrollTo({
    top:0,
    behavior:"smooth"
  });

  document.querySelectorAll(".navItem")
    .forEach(n => {
      n.classList.remove("activeNav");
    });
}


// CREATOR

function createProject(){

  alert(
    "🚀 New Creator Project Started!"
  );
}


// AI

function sendAI(){

  const input =
    document.getElementById("prompt");

  const chat =
    document.getElementById("chat");

  const text =
    input.value.trim();

  if(!text) return;

  chat.innerHTML += `
    <div class="message user">
      ${escapeHTML(text)}
    </div>
  `;

  input.value="";

  setTimeout(() => {

    chat.innerHTML += `
      <div class="message ai">
        ✨ Creator AI received your idea.
        Connect your AI API/backend here
        for a real AI response.
      </div>
    `;

    chat.scrollTop =
      chat.scrollHeight;

  },500);
}


// WRITING

function saveWriting(){

  const text =
    document.getElementById(
      "writingBox"
    ).value;

  if(!text.trim()){

    alert("Please write something first.");

    return;
  }

  localStorage.setItem(
    "creatorWriting",
    text
  );

  alert(
    "✅ Writing saved!"
  );
}


// SETTINGS

function openSettings(){

  alert(
    "Creator Settings\n\n" +
    "Account\n" +
    "Appearance\n" +
    "Notifications\n" +
    "Privacy\n" +
    "About Creator"
  );
}


// SECURITY

function escapeHTML(text){

  const div =
    document.createElement("div");

  div.textContent=text;

  return div.innerHTML;
}


// LOAD SAVED WRITING

window.addEventListener(
  "load",
  () => {

    const saved =
      localStorage.getItem(
        "creatorWriting"
      );

    if(saved){

      document.getElementById(
        "writingBox"
      ).value=saved;
    }
  }
);
______________lip/main.dark____________
import 'package:flutter/material.dart';

void main() {
  runApp(const CreatorApp());
}

class CreatorApp extends StatelessWidget {
  const CreatorApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      title: 'Creator',
      theme: ThemeData(
        brightness: Brightness.dark,
        scaffoldBackgroundColor: const Color(0xff060914),
        colorScheme: ColorScheme.fromSeed(
          seedColor: const Color(0xff5c6cff),
          brightness: Brightness.dark,
        ),
        useMaterial3: true,
      ),
      home: const CreatorHome(),
    );
  }
}

// --------------------------------------------------
// MAIN APP
// --------------------------------------------------

class CreatorHome extends StatefulWidget {
  const CreatorHome({super.key});

  @override
  State<CreatorHome> createState() => _CreatorHomeState();
}

class _CreatorHomeState extends State<CreatorHome> {
  int selectedIndex = 0;

  final List<Widget> pages = const [
    HomePage(),
    CreatePage(),
    CreatorAIPage(),
    ProfilePage(),
  ];

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: pages[selectedIndex],

      bottomNavigationBar: NavigationBar(
        selectedIndex: selectedIndex,
        onDestinationSelected: (index) {
          setState(() {
            selectedIndex = index;
          });
        },

        destinations: const [
          NavigationDestination(
            icon: Icon(Icons.home_outlined),
            selectedIcon: Icon(Icons.home),
            label: 'Home',
          ),

          NavigationDestination(
            icon: Icon(Icons.add_circle_outline),
            selectedIcon: Icon(Icons.add_circle),
            label: 'Creator',
          ),

          NavigationDestination(
            icon: Icon(Icons.auto_awesome_outlined),
            selectedIcon: Icon(Icons.auto_awesome),
            label: 'AI',
          ),

          NavigationDestination(
            icon: Icon(Icons.person_outline),
            selectedIcon: Icon(Icons.person),
            label: 'Profile',
          ),
        ],
      ),
    );
  }
}

// --------------------------------------------------
// HOME
// --------------------------------------------------

class HomePage extends StatelessWidget {
  const HomePage({super.key});

  @override
  Widget build(BuildContext context) {
    return SafeArea(
      child: CustomScrollView(
        slivers: [

          SliverAppBar(
            backgroundColor: Colors.transparent,
            floating: true,
            title: Row(
              children: [

                Container(
                  width: 44,
                  height: 44,
                  decoration: BoxDecoration(
                    borderRadius: BorderRadius.circular(14),
                    gradient: const LinearGradient(
                      colors: [
                        Color(0xff665cff),
                        Color(0xff00d9ff),
                      ],
                    ),
                  ),
                  child: const Center(
                    child: Text(
                      'C',
                      style: TextStyle(
                        fontSize: 24,
                        fontWeight: FontWeight.bold,
                      ),
                    ),
                  ),
                ),

                const SizedBox(width: 12),

                const Text(
                  'Creator',
                  style: TextStyle(
                    fontWeight: FontWeight.bold,
                  ),
                ),
              ],
            ),
          ),

          SliverToBoxAdapter(
            child: Padding(
              padding: const EdgeInsets.all(20),
              child: Column(
                crossAxisAlignment:
                    CrossAxisAlignment.start,
                children: [

                  const Text(
                    'Create.\nImagine.\nShare.',
                    style: TextStyle(
                      fontSize: 46,
                      height: 1,
                      fontWeight: FontWeight.bold,
                    ),
                  ),

                  const SizedBox(height: 18),

                  const Text(
                    'One creative workspace for your '
                    'ideas, design, writing, music, '
                    'video and 3D creation.',
                    style: TextStyle(
                      color: Colors.white60,
                      fontSize: 15,
                      height: 1.5,
                    ),
                  ),

                  const SizedBox(height: 24),

                  FilledButton.icon(
                    onPressed: () {},
                    icon: const Icon(Icons.add),
                    label: const Text(
                      'Start Creating',
                    ),
                  ),

                  const SizedBox(height: 30),

                  const Text(
                    'Creative Tools',
                    style: TextStyle(
                      fontSize: 22,
                      fontWeight: FontWeight.bold,
                    ),
                  ),

                  const SizedBox(height: 15),
                ],
              ),
            ),
          ),

          SliverPadding(
            padding: const EdgeInsets.symmetric(
              horizontal: 20,
            ),

            sliver: SliverGrid(
              delegate: SliverChildListDelegate(
                const [
                  ToolCard(
                    icon: Icons.palette,
                    title: 'Art & Design',
                    subtitle: 'Visual creation',
                  ),

                  ToolCard(
                    icon: Icons.edit,
                    title: 'Writing',
                    subtitle: 'Stories & ideas',
                  ),

                  ToolCard(
                    icon: Icons.music_note,
                    title: 'Music',
                    subtitle: 'Create sounds',
                  ),

                  ToolCard(
                    icon: Icons.video_library,
                    title: 'Video',
                    subtitle: 'Create videos',
                  ),

                  ToolCard(
                    icon: Icons.view_in_ar,
                    title: '3D Creator',
                    subtitle: 'Build 3D ideas',
                  ),

                  ToolCard(
                    icon: Icons.auto_awesome,
                    title: 'Creator AI',
                    subtitle: 'AI assistant',
                  ),
                ],
              ),

              gridDelegate:
                  const SliverGridDelegateWithFixedCrossAxisCount(
                crossAxisCount: 2,
                crossAxisSpacing: 14,
                mainAxisSpacing: 14,
                childAspectRatio: .95,
              ),
            ),
          ),

          const SliverToBoxAdapter(
            child: SizedBox(height: 30),
          ),
        ],
      ),
    );
  }
}

// --------------------------------------------------
// TOOL CARD
// --------------------------------------------------

class ToolCard extends StatelessWidget {
  final IconData icon;
  final String title;
  final String subtitle;

  const ToolCard({
    super.key,
    required this.icon,
    required this.title,
    required this.subtitle,
  });

  @override
  Widget build(BuildContext context) {
    return Card(
      elevation: 0,
      color: const Color(0xff10172a),
      shape: RoundedRectangleBorder(
        borderRadius: BorderRadius.circular(22),
        side: const BorderSide(
          color: Color(0xff263654),
        ),
      ),

      child: InkWell(
        borderRadius: BorderRadius.circular(22),
        onTap: () {},

        child: Padding(
          padding: const EdgeInsets.all(18),

          child: Column(
            crossAxisAlignment:
                CrossAxisAlignment.start,

            mainAxisAlignment:
                MainAxisAlignment.center,

            children: [

              Container(
                width: 55,
                height: 55,

                decoration: BoxDecoration(
                  borderRadius:
                      BorderRadius.circular(17),

                  gradient:
                      const LinearGradient(
                    colors: [
                      Color(0xff575cff),
                      Color(0xff00cfff),
                    ],
                  ),
                ),

                child: Icon(
                  icon,
                  size: 28,
                  color: Colors.white,
                ),
              ),

              const SizedBox(height: 18),

              Text(
                title,
                style: const TextStyle(
                  fontSize: 16,
                  fontWeight: FontWeight.bold,
                ),
              ),

              const SizedBox(height: 6),

              Text(
                subtitle,
                style: const TextStyle(
                  fontSize: 12,
                  color: Colors.white54,
                ),
              ),
            ],
          ),
        ),
      ),
    );
  }
}

// --------------------------------------------------
// CREATE
// --------------------------------------------------

class CreatePage extends StatelessWidget {
  const CreatePage({super.key});

  @override
  Widget build(BuildContext context) {
    return SafeArea(
      child: Padding(
        padding: const EdgeInsets.all(20),

        child: Column(
          crossAxisAlignment:
              CrossAxisAlignment.start,

          children: [

            const Text(
              '+ Creator',
              style: TextStyle(
                fontSize: 32,
                fontWeight: FontWeight.bold,
              ),
            ),

            const SizedBox(height: 10),

            const Text(
              'Choose what you want to create.',
              style: TextStyle(
                color: Colors.white54,
              ),
            ),

            const SizedBox(height: 25),

            Expanded(
              child: ListView(
                children: const [

                  CreateItem(
                    icon: Icons.palette,
                    title: 'Art & Design',
                  ),

                  CreateItem(
                    icon: Icons.edit,
                    title: 'Writing',
                  ),

                  CreateItem(
                    icon: Icons.music_note,
                    title: 'Music',
                  ),

                  CreateItem(
                    icon: Icons.video_library,
                    title: 'Video',
                  ),

                  CreateItem(
                    icon: Icons.view_in_ar,
                    title: '3D Creator',
                  ),
                ],
              ),
            ),
          ],
        ),
      ),
    );
  }
}

class CreateItem extends StatelessWidget {
  final IconData icon;
  final String title;

  const CreateItem({
    super.key,
    required this.icon,
    required this.title,
  });

  @override
  Widget build(BuildContext context) {
    return Card(
      color: const Color(0xff10172a),

      child: ListTile(
        contentPadding:
            const EdgeInsets.all(12),

        leading: Icon(
          icon,
          color: const Color(0xff62dcff),
          size: 30,
        ),

        title: Text(
          title,
          style: const TextStyle(
            fontWeight: FontWeight.bold,
          ),
        ),

        trailing:
            const Icon(Icons.chevron_right),

        onTap: () {},
      ),
    );
  }
}

// --------------------------------------------------
// CREATOR AI
// --------------------------------------------------

class CreatorAIPage extends StatefulWidget {
  const CreatorAIPage({super.key});

  @override
  State<CreatorAIPage> createState() =>
      _CreatorAIPageState();
}

class _CreatorAIPageState
    extends State<CreatorAIPage> {

  final TextEditingController controller =
      TextEditingController();

  final List<Map<String, String>> messages = [
    {
      'type': 'ai',
      'text':
          '👋 Hello! I am Creator AI. '
          'What would you like to create?',
    }
  ];

  void sendMessage() {

    final text =
        controller.text.trim();

    if (text.isEmpty) return;

    setState(() {

      messages.add({
        'type': 'user',
        'text': text,
      });

      controller.clear();

      messages.add({
        'type': 'ai',
        'text':
            '✨ Your idea has been received. '
            'Connect an AI API here for a real response.',
      });
    });
  }

  @override
  Widget build(BuildContext context) {

    return SafeArea(
      child: Column(
        children: [

          const Padding(
            padding: EdgeInsets.all(20),

            child: Align(
              alignment: Alignment.centerLeft,

              child: Text(
                '✨ Creator AI',
                style: TextStyle(
                  fontSize: 30,
                  fontWeight: FontWeight.bold,
                ),
              ),
            ),
          ),

          Expanded(
            child: ListView.builder(
              padding:
                  const EdgeInsets.symmetric(
                horizontal: 20,
              ),

              itemCount: messages.length,

              itemBuilder: (context, index) {

                final message =
                    messages[index];

                final isUser =
                    message['type'] == 'user';

                return Align(
                  alignment: isUser
                      ? Alignment.centerRight
                      : Alignment.centerLeft,

                  child: Container(
                    margin:
                        const EdgeInsets.only(
                      bottom: 12,
                    ),

                    padding:
                        const EdgeInsets.all(15),

                    constraints:
                        const BoxConstraints(
                      maxWidth: 330,
                    ),

                    decoration:
                        BoxDecoration(
                      color: isUser
                          ? const Color(0xff4f5cff)
                          : const Color(0xff101a32),

                      borderRadius:
                          BorderRadius.circular(18),
                    ),

                    child: Text(
                      message['text']!,
                    ),
                  ),
                );
              },
            ),
          ),

          Padding(
            padding: const EdgeInsets.all(12),

            child: Row(
              children: [

                Expanded(
                  child: TextField(
                    controller: controller,

                    onSubmitted: (_) {
                      sendMessage();
                    },

                    decoration:
                        InputDecoration(
                      hintText:
                          'Ask Creator AI...',

                      filled: true,

                      fillColor:
                          const Color(0xff10172a),

                      border:
                          OutlineInputBorder(
                        borderRadius:
                            BorderRadius.circular(18),

                        borderSide:
                            BorderSide.none,
                      ),
                    ),
                  ),
                ),

                IconButton(
                  onPressed: sendMessage,
                  icon: const Icon(
                    Icons.send,
                    color: Color(0xff62dcff),
                  ),
                ),
              ],
            ),
          ),
        ],
      ),
    );
  }
}

// --------------------------------------------------
// PROFILE
// --------------------------------------------------

class ProfilePage extends StatelessWidget {
  const ProfilePage({super.key});

  @override
  Widget build(BuildContext context) {

    return SafeArea(
      child: Center(
        child: Column(
          mainAxisAlignment:
              MainAxisAlignment.center,

          children: [

            Container(
              width: 110,
              height: 110,

              decoration:
                  const BoxDecoration(
                shape: BoxShape.circle,

                gradient:
                    LinearGradient(
                  colors: [
                    Color(0xff5d5cff),
                    Color(0xff00d9ff),
                  ],
                ),
              ),

              child: const Center(
                child: Text(
                  'C',
                  style: TextStyle(
                    fontSize: 45,
                    fontWeight: FontWeight.bold,
                  ),
                ),
              ),
            ),

            const SizedBox(height: 20),

            const Text(
              'Creator',
              style: TextStyle(
                fontSize: 25,
                fontWeight: FontWeight.bold,
              ),
            ),

            const SizedBox(height: 5),

            const Text(
              '@creator',
              style: TextStyle(
                color: Colors.white54,
              ),
            ),

            const SizedBox(height: 25),

            OutlinedButton.icon(
              onPressed: () {},
              icon: const Icon(Icons.edit),
              label: const Text(
                'Edit Profile',
              ),
            ),
          ],
        ),
      ),
    );
  }
}
