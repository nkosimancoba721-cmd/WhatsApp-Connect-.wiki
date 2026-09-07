import 'package:flutter/material.dart';
import 'screens/login_screen.dart';

void main() {
  runApp(const ChatConnectApp());
}

class ChatConnectApp extends StatelessWidget {
  const ChatConnectApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      title: 'ChatConnect',
      theme: ThemeData(
        primarySwatch: Colors.green,
      ),
      home: const LoginScreen(),
    );
  }
}