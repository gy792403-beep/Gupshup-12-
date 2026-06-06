import 'package:flutter/material.dart';

void main() {
  runApp(const GupShupApp());
}

class GupShupApp extends StatelessWidget {
  const GupShupApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'GupShup',
      debugShowCheckedModeBanner: false,
      theme: ThemeData.dark().copyWith(
        scaffoldBackgroundColor: const Color(0xFF071219), // Dark slate background
        appBarTheme: const AppBarTheme(
          backgroundColor: Color(0xFF071219),
          elevation: 0,
        ),
      ),
      home: const HomeScreen(),
    );
  }
}

class HomeScreen extends StatefulWidget {
  const HomeScreen({super.key});

  @override
  State<HomeScreen> createState() => _HomeScreenState();
}

class _HomeScreenState extends State<HomeScreen> {
  int _selectedIndex = 1; // Default selected tab 'Status'

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text(
          'GupShup',
          style: TextStyle(
            color: Color(0xFF00BFA5), // Teal/Green logo color
            fontWeight: FontWeight.bold,
            fontSize: 24,
            letterSpacing: 0.5,
          ),
        ),
        actions: [
          // Reels Button
          Container(
            margin: const EdgeInsets.symmetric(vertical: 10, horizontal: 8),
            padding: const EdgeInsets.symmetric(horizontal: 12),
            decoration: BoxDecoration(
              border: Border.all(color: Colors.tealAccent.withOpacity(0.5), width: 1.5),
              borderRadius: BorderRadius.circular(20),
              color: Colors.teal.withOpacity(0.1),
            ),
            child: Row(
              mainAxisSize: MainAxisSize.min,
              children: const [
                Icon(Icons.video_library_outlined, size: 16, color: Colors.white),
                SizedBox(width: 4),
                Text(
                  'Reels',
                  style: TextStyle(
                    color: Colors.white,
                    fontWeight: FontWeight.bold,
                    fontSize: 13,
                  ),
                ),
              ],
            ),
          ),
          // Grid Menu Icon
          IconButton(
            icon: const Icon(Icons.grid_view_rounded, color: Colors.grey, size: 24),
            onPressed: () {},
          ),
          // Plus (+) Icon with colored background
          Container(
            margin: const EdgeInsets.only(right: 16, left: 8),
            decoration: const BoxDecoration(
              color: Color(0xFF00BFA5),
              shape: BoxShape.circle,
            ),
            child: IconButton(
              icon: const Icon(Icons.add, color: Colors.white, size: 20),
              onPressed: () {},
            ),
          ),
        ],
      ),
      body: SingleChildScrollView(
        physics: const BouncingScrollPhysics(),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            // Title: Updates & View active updates...
            Padding(
              padding: const EdgeInsets.symmetric(horizontal: 16.0, vertical: 12.0),
              child: Row(
                mainAxisAlignment: MainAxisAlignment.spaceBetween,
                children: [
                  Column(
                    crossAxisAlignment: CrossAxisAlignment.start,
                    children: [
                      const Text(
                        'Updates',
                        style: TextStyle(
                          fontSize: 26,
                          fontWeight: FontWeight.bold,
                          color: Colors.white,
                        ),
                      ),
                      const SizedBox(height: 4),
                      Text(
                        'View active updates from your circles',
                        style: TextStyle(
                          color: Colors.grey[400],
                          fontSize: 14,
                        ),
                      ),
                    ],
                  ),
                  const Icon(Icons.more_horiz, color: Colors.grey, size: 28),
                ],
              ),
            ),
            const SizedBox(height: 16),

            // STATUS Section Title
            Padding(
              padding: const EdgeInsets.symmetric(horizontal: 16.0),
              child: Text(
                'STATUS',
                style: TextStyle(
                  color: Colors.tealAccent[400],
                  fontWeight: FontWeight.bold,
                  fontSize: 14,
                  letterSpacing: 1.2,
                ),
              ),
            ),

            // My Status Card Row
            Container(
              margin: const EdgeInsets.symmetric(horizontal: 16, vertical: 10),
              padding: const EdgeInsets.all(14),
              decoration: BoxDecoration(
                color: const Color(0xFF11212B),
                borderRadius: BorderRadius.circular(16),
                border: Border.all(color: Colors.white.withOpacity(0.05)),
              ),
              child: Row(
                children: [
                  // Profile image placeholder with green add badge
                  Stack(
                    children: [
                      CircleAvatar(
                        radius: 26,
                        backgroundColor: Colors.teal.withOpacity(0.2),
                        child: const Icon(Icons.person, color: Colors.tealAccent, size: 28),
                      ),
                      Positioned(
                        bottom: 0,
                        right: 0,
                        child: Container(
                          padding: const EdgeInsets.all(2),
                          decoration: const BoxDecoration(
                            color: Color(0xFF00BFA5),
                            shape: BoxShape.circle,
                          ),
                          child: const Icon(Icons.add, size: 14, color: Colors.white),
                        ),
                      )
                    ],
                  ),
                  const SizedBox(width: 16),
                  Expanded(
                    child: Column(
                      crossAxisAlignment: CrossAxisAlignment.start,
                      children: [
                        const Text(
                          'My Status',
                          style: TextStyle(
                            fontSize: 16,
                            fontWeight: FontWeight.bold,
                            color: Colors.white,
                          ),
                        ),
                        const SizedBox(height: 4),
                        Text(
                          'Tap to share an update with your friends',
                          style: TextStyle(
                            fontSize: 13,
                            color: Colors.grey[400],
                          ),
                        ),
                      ],
                    ),
                  ),
                  // Edit (Pencil) Icon
                  Container(
                    padding: const EdgeInsets.all(8),
                    decoration: BoxDecoration(
                      color: Colors.white.withOpacity(0.05),
                      shape: BoxShape.circle,
                    ),
                    child: const Icon(Icons.edit, size: 20, color: Colors.grey),
                  ),
                ],
              ),
            ),

            // RECENT UPDATES Section Title
            Padding(
              padding: const EdgeInsets.symmetric(horizontal: 16.0, vertical: 10),
              child: Text(
                'RECENT UPDATES',
                style: TextStyle(
                  color: import 'package:flutter/material.dart';

void main() {
  runApp(const GupShupApp());
}

class GupShupApp extends StatelessWidget {
  const GupShupApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'GupShup',
      debugShowCheckedModeBanner: false,
      theme: ThemeData.dark().copyWith(
        scaffoldBackgroundColor: const Color(0xFF071219), // Dark slate background
        appBarTheme: const AppBarTheme(
          backgroundColor: Color(0xFF071219),
          elevation: 0,
        ),
      ),
      home: const HomeScreen(),
    );
  }
}

class HomeScreen extends StatefulWidget {
  const HomeScreen({super.key});

  @override
  State<HomeScreen> createState() => _HomeScreenState();
}

class _HomeScreenState extends State<HomeScreen> {
  int _selectedIndex = 1; // Default selected tab 'Status'

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text(
          'GupShup',
          style: TextStyle(
            color: Color(0xFF00BFA5), // Teal/Green logo color
            fontWeight: FontWeight.bold,
            fontSize: 24,
            letterSpacing: 0.5,
          ),
        ),
        actions: [
          // Reels Button
          Container(
            margin: const EdgeInsets.symmetric(vertical: 10, horizontal: 8),
            padding: const EdgeInsets.symmetric(horizontal: 12),
            decoration: BoxDecoration(
              border: Border.all(color: Colors.tealAccent.withOpacity(0.5), width: 1.5),
              borderRadius: BorderRadius.circular(20),
              color: Colors.teal.withOpacity(0.1),
            ),
            child: Row(
              mainAxisSize: MainAxisSize.min,
              children: const [
                Icon(Icons.video_library_outlined, size: 16, color: Colors.white),
                SizedBox(width: 4),
                Text(
                  'Reels',
                  style: TextStyle(
                    color: Colors.white,
                    fontWeight: FontWeight.bold,
                    fontSize: 13,
                  ),
                ),
              ],
            ),
          ),
          // Grid Menu Icon
          IconButton(
            icon: const Icon(Icons.grid_view_rounded, color: Colors.grey, size: 24),
            onPressed: () {},
          ),
          // Plus (+) Icon with colored background
          Container(
            margin: const EdgeInsets.only(right: 16, left: 8),
            decoration: const BoxDecoration(
              color: Color(0xFF00BFA5),
              shape: BoxShape.circle,
            ),
            child: IconButton(
              icon: const Icon(Icons.add, color: Colors.white, size: 20),
              onPressed: () {},
            ),
          ),
        ],
      ),
      body: SingleChildScrollView(
        physics: const BouncingScrollPhysics(),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            // Title: Updates & View active updates...
            Padding(
              padding: const EdgeInsets.symmetric(horizontal: 16.0, vertical: 12.0),
              child: Row(
                mainAxisAlignment: MainAxisAlignment.spaceBetween,
                children: [
                  Column(
                    crossAxisAlignment: CrossAxisAlignment.start,
                    children: [
                      const Text(
                        'Updates',
                        style: TextStyle(
                          fontSize: 26,
                          fontWeight: FontWeight.bold,
                          color: Colors.white,
                        ),
                      ),
                      const SizedBox(height: 4),
                      Text(
                        'View active updates from your circles',
                        style: TextStyle(
                          color: Colors.grey[400],
                          fontSize: 14,
                        ),
                      ),
                    ],
                  ),
                  const Icon(Icons.more_horiz, color: Colors.grey, size: 28),
                ],
              ),
            ),
            const SizedBox(height: 16),

            // STATUS Section Title
            Padding(
              padding: const EdgeInsets.symmetric(horizontal: 16.0),
              child: Text(
                'STATUS',
                style: TextStyle(
                  color: Colors.tealAccent[400],
                  fontWeight: FontWeight.bold,
                  fontSize: 14,
                  letterSpacing: 1.2,
                ),
              ),
            ),

            // My Status Card Row
            Container(
              margin: const EdgeInsets.symmetric(horizontal: 16, vertical: 10),
              padding: const EdgeInsets.all(14),
              decoration: BoxDecoration(
                color: const Color(0xFF11212B),
                borderRadius: BorderRadius.circular(16),
                border: Border.all(color: Colors.white.withOpacity(0.05)),
              ),
              child: Row(
                children: [
                  // Profile image placeholder with green add badge
                  Stack(
                    children: [
                      CircleAvatar(
                        radius: 26,
                        backgroundColor: Colors.teal.withOpacity(0.2),
                        child: const Icon(Icons.person, color: Colors.tealAccent, size: 28),
                      ),
                      Positioned(
                        bottom: 0,
                        right: 0,
                        child: Container(
                          padding: const EdgeInsets.all(2),
                          decoration: const BoxDecoration(
                            color: Color(0xFF00BFA5),
                            shape: BoxShape.circle,
                          ),
                          child: const Icon(Icons.add, size: 14, color: Colors.white),
                        ),
                      )
                    ],
                  ),
                  const SizedBox(width: 16),
                  Expanded(
                    child: Column(
                      crossAxisAlignment: CrossAxisAlignment.start,
                      children: [
                        const Text(
                          'My Status',
                          style: TextStyle(
                            fontSize: 16,
                            fontWeight: FontWeight.bold,
                            color: Colors.white,
                          ),
                        ),
                        const SizedBox(height: 4),
                        Text(
                          'Tap to share an update with your friends',
                          style: TextStyle(
                            fontSize: 13,
                            color: Colors.grey[400],
                          ),
                        ),
                      ],
                    ),
                  ),
                  // Edit (Pencil) Icon
                  Container(
                    padding: const EdgeInsets.all(8),
                    decoration: BoxDecoration(
                      color: Colors.white.withOpacity(0.05),
                      shape: BoxShape.circle,
                    ),
                    child: const Icon(Icons.edit, size: 20, color: Colors.grey),
                  ),
                ],
              ),
            ),

            // RECENT UPDATES Section Title
            Padding(
              padding: const EdgeInsets.symmetric(horizontal: 16.0, vertical: 10),
              child: Text(
                'RECENT UPDATES',
                style: TextStyle(
                  color: Colors.grey[400],
                  fontWeight: FontWeight.bold,
                  fontSize: 13,
                  letterSpacing: 1.2,
                ),
              ),
            ),

            // Recent Updates List Card
            Container(
              margin: const EdgeInsets.symmetric(horizontal: 16),
              padding: const EdgeInsets.all(14),
              decoration: BoxDecoration(
                color: const Color(0xFF11212B),
                borderRadius: BorderRadius.circular(16),
                border: Border.all(color: Colors.white.withOpacity(0.05)),
              ),
              child: Column(
                children: [
                  _buildUpdateItem(
                    name: 'Sameer 📸',
                    time: '1 hour ago',
                    statusText: '"Chasing sunsets in the old bazaar city. ...',
                    badgeEmoji: '👍',
                    avatarColor: Colors.blueAccent,
                  ),
                  const Divider(color: Colors.white10, height: 28),
                  _buildUpdateItem(
                    name: 'Aisha 🌅',
                    time: '3 hours ago',
                    statusText: '"Best wood-fired pizza in town! Absolut...',
                    badgeEmoji: '🍕',
                    avatarColor: Colors.orangeAccent,
                  ),
                  const Divider(color: Colors.white10, height: 28),
                  _buildUpdateItem(
                    name: 'Love Guru 💘',
                    time: '5 hours ago',
                    statusText: '"Spotted standard couples in the park. ...',
                    badgeEmoji: '🔥',
                    avatarColor: Colors.pinkAccent,
                  ),
                ],
              ),
            ),

            // End-to-End Secure Notice Card
            Container(
              margin: const EdgeInsets.all(16),
              padding: const EdgeInsets.all(16),
              decoration: BoxDecoration(
                color: const Color(0xFF11212B).withOpacity(0.5),
                borderRadius: BorderRadius.circular(16),
              ),
              child: Row(
                crossAxisAlignment: CrossAxisAlignment.start,
                children: [
                  const Icon(Icons.lock_outline, color: Color(0xFF00BFA5), size: 24),
                  const SizedBox(width: 12),
                  Expanded(
                    child: Column(
                      crossAxisAlignment: CrossAxisAlignment.start,
                      children: [
                        const Text(
                          'END-TO-END SECURE',
                          style: TextStyle(
                            color: Colors.white,
                            fontWeight: FontWeight.bold,
                            fontSize: 12,
                            letterSpacing: 1.0,
                          ),
                        ),
                        const SizedBox(height: 4),
                        Text(
                          'Your status updates and chats are confidential. Only the people you choose can see them.',
                          style: TextStyle(
                            color: Colors.grey[400],
                            fontSize: 12,
                            height: 1.4,
                          ),
                        ),
                      ],
                    ),
                  ),
                ],
              ),
            ),
            const SizedBox(height: 20),
          ],
        ),
      ),
      bottomNavigationBar: BottomNavigationBar(
        type: BottomNavigationBarType.fixed,
        backgroundColor: const Color(0xFF071219),
        selectedItemColor: const Color(0xFF00BFA5),
        unselectedItemColor: Colors.grey[500],
        currentIndex: _selectedIndex,
        selectedFontSize: 11,
        unselectedFontSize: 11,
        onTap: (index) {
          setState(() {
            _selectedIndex = index;
          });
        },
        items: const [
          BottomNavigationBarItem(
            icon: Icon(Icons.chat_bubble_outline, size: 24),
            label: 'Chats',
          ),
          BottomNavigationBarItem(
            icon: Icon(Icons.adjust_rounded, size: 24),
            label: 'Status',
          ),
          BottomNavigationBarItem(
            icon: Icon(Icons.currency_rupee_rounded, size: 24),
            label: 'Payments',
          ),
          BottomNavigationBarItem(
            icon: Icon(Icons.storefront_outlined, size: 24),
            label: 'Market',
          ),
          BottomNavigationBarItem(
            icon: Icon(Icons.groups_outlined, size: 24),
            label: 'Groups',
          ),
          BottomNavigationBarItem(
            icon: Icon(Icons.person_outline_rounded, size: 24),
            label: 'Profile',
          ),
        ],
      ),
    );
  }

  // Helper method to build status items cleanly without layout errors
  Widget _buildUpdateItem({
    required String name,
    required String time,
    required String statusText,
    required String badgeEmoji,
    required Color avatarColor,
  }) {
    return Row(
      children: [
        // Safe profile container with a teal-colored ring and emoji badge
        Stack(
          children: [
            Container(
              padding: const EdgeInsets.all(2.5),
              decoration: BoxDecoration(
                shape: BoxShape.circle,
                border: Border.all(
                  color: const Color(0xFF00BFA5), // Teal active-status ring
                  width: 1.5,
                ),
              ),
              child: CircleAvatar(
                radius: 24,
                backgroundColor: avatarColor.withOpacity(0.15),
                child: Icon(Icons.person, color: avatarColor, size: 24),
              ),
            ),
            Positioned(
              bottom: 0,
              right: 0,
              child: Container(
                padding: const EdgeInsets.all(2),
                decoration: const BoxDecoration(
                  color: Color(0xFF11212B),
                  shape: BoxShape.circle,
                ),
                child: Text(
                  badgeEmoji,
                  style: const TextStyle(fontSize: 12),
                ),
              ),
            )
          ],
        ),
        const SizedBox(width: 16),
        // Text details (Name, Time, and Status message)
        Expanded(
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.start,
            children: [
              Row(
                mainAxisAlignment: MainAxisAlignment.spaceBetween,
                children: [
                  Text(
                    name,
                    style: const TextStyle(
                      fontSize: 16,
                      fontWeight: FontWeight.bold,
                      color: Colors.white,
                    ),
                  ),
                  Text(
                    time,
                    style: TextStyle(
                      fontSize: 12,
                      color: Colors.grey[400],
                    ),
                    
                  ),
                ],
              ),
              const SizedBox(height: 6),
              Text(
                statusText,
                style: TextStyle(
                  fontSize: 13,
                  fontStyle: FontStyle.italic,
                  color: Colors.grey[300],
                ),
                maxLines: 1,
                overflow: TextOverflow.ellipsis,
              ),
            ],
          ),
        ),
      ],
    );
  }
}Colors.grey[400],
                  fontWeight: FontWeight.bold,
                  fontSize: 13,
                  letterSpacing: 1.2,
                ),
              ),
            ),

            // Recent Updates List Card
            Container(
              margin: const EdgeInsets.symmetric(horizontal: 16),
              padding: const EdgeInsets.all(14),
              decoration: BoxDecoration(
                color: const Color(0xFF11212B),
                borderRadius: BorderRadius.circular(16),
                border: Border.all(color: Colors.white.withOpacity(0.05)),
              ),
              child: Column(
                children: [
                  _buildUpdateItem(
                    name: 'Sameer 📸',
                    time: '1 hour ago',
                    statusText: '"Chasing sunsets in the old bazaar city. ...',
                    badgeEmoji: '👍',
                    avatarColor: Colors.blueAccent,
                  ),
                  const Divider(color: Colors.white10, height: 28),
                  _buildUpdateItem(
                    name: 'Aisha 🌅',
                    time: '3 hours ago',
                    statusText: '"Best wood-fired pizza in town! Absolut...',
                    badgeEmoji: '🍕',
                    avatarColor: Colors.orangeAccent,
                  ),
                  const Divider(color: Colors.white10, height: 28),
                  _buildUpdateItem(
                    name: 'Love Guru 💘',
                    time: '5 hours ago',
                    statusText: '"Spotted standard couples in the park. ...',
                    badgeEmoji: '🔥',
                    avatarColor: Colors.pinkAccent,
                  ),
                ],
              ),
            ),

            // End-to-End Secure Notice Card
            Container(
              margin: const EdgeInsets.all(16),
              padding: const EdgeInsets.all(16),
              decoration: BoxDecoration(
                color: const Color(0xFF11212B).withOpacity(0.5),
                borderRadius: BorderRadius.circular(16),
              ),
              child: Row(
                crossAxisAlignment: CrossAxisAlignment.start,
                children: [
                  const Icon(Icons.lock_outline, color: Color(0xFF00BFA5), size: 24),
                  const SizedBox(width: 12),
                  Expanded(
                    child: Column(
                      crossAxisAlignment: CrossAxisAlignment.start,
                      children: [
                        const Text(
                          'END-TO-END SECURE',
                          style: TextStyle(
                            color: Colors.white,
                            fontWeight: FontWeight.bold,
                            fontSize: 12,
                            letterSpacing: 1.0,
                          ),
                        ),
                        const SizedBox(height: 4),
                        Text(
                          'Your status updates and chats are confidential. Only the people you choose can see them.',
                          style: TextStyle(
                            color: Colors.grey[400],
                            fontSize: 12,
                            height: 1.4,
                          ),
                        ),
                      ],
                    ),
                  ),
                ],
              ),
            ),
            const SizedBox(height: 20),
          ],
        ),
      ),
      bottomNavigationBar: BottomNavigationBar(
        type: BottomNavigationBarType.fixed,
        backgroundColor: const Color(0xFF071219),
        selectedItemColor: const Color(0xFF00BFA5),
        unselectedItemColor: Colors.grey[500],
        currentIndex: _selectedIndex,
        selectedFontSize: 11,
        unselectedFontSize: 11,
