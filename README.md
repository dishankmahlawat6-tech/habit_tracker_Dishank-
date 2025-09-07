# habit_tracker _Dishank-
import 'package:flutter/material.dart';
import 'package:intl/intl.dart';
import 'dart:math';

// A simple ID generator
String generateId() {
  return Random().nextInt(999999).toString();
}

void main() {
  runApp(const HabitTrackerApp());
}

// Enum to differentiate between Tasks and Habits
enum ItemType { task, habit }

// Data model for a trackable item (task or habit)
class TrackableItem {
  final String id;
  String name;
  final ItemType type;
  bool isCompletedToday;
  int streak;
  DateTime? lastCompleted;

  TrackableItem({
    required this.id,
    required this.name,
    required this.type,
    this.isCompletedToday = false,
    this.streak = 0,
    this.lastCompleted,
  });
}

// Data model for a completion record in the history
class CompletionRecord {
  final String name;
  final DateTime completionDate;
  final ItemType type;

  CompletionRecord({
    required this.name,
    required this.completionDate,
    required this.type,
  });
}

class HabitTrackerApp extends StatelessWidget {
  const HabitTrackerApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Task & Habit Tracker',
      debugShowCheckedModeBanner: false,
      theme: ThemeData(
        brightness: Brightness.dark,
        primaryColor: Colors.blueGrey[900],
        scaffoldBackgroundColor: Colors.blueGrey[900],
        cardColor: Colors.blueGrey[800],
        floatingActionButtonTheme: const FloatingActionButtonThemeData(
          backgroundColor: Colors.tealAccent,
          foregroundColor: Colors.black,
        ),
        appBarTheme: AppBarTheme(
          backgroundColor: Colors.blueGrey[900],
          elevation: 0,
        ),
        colorScheme: ColorScheme.fromSwatch(
          brightness: Brightness.dark,
          primarySwatch: Colors.blueGrey,
        ).copyWith(
          secondary: Colors.tealAccent,
        ),
        useMaterial3: true,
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
  final List<TrackableItem> _items = [];
  final List<CompletionRecord> _history = [];

  @override
  void initState() {
    super.initState();
    _resetDailyStatus();
  }

  // Resets the completion status of all items at the start of a new day.
  void _resetDailyStatus() {
    final now = DateTime.now();
    final today = DateTime(now.year, now.month, now.day);

    setState(() {
      for (var item in _items) {
        // If the item was completed, check if it was before today
        if (item.isCompletedToday && item.lastCompleted != null) {
          final lastCompletionDate = DateTime(
            item.lastCompleted!.year,
            item.lastCompleted!.month,
            item.lastCompleted!.day,
          );

          if (lastCompletionDate.isBefore(today)) {
            item.isCompletedToday = false;
            // Check if streak should be broken for habits
            if (item.type == ItemType.habit) {
              final yesterday = today.subtract(const Duration(days: 1));
              if (!lastCompletionDate.isAtSameMomentAs(yesterday)) {
                item.streak = 0; // Break streak
              }
            }
          }
        } else if (item.type == ItemType.habit && item.lastCompleted != null) {
           // Also break streak if not completed for more than a day
           final lastCompletionDate = DateTime(
            item.lastCompleted!.year,
            item.lastCompleted!.month,
            item.lastCompleted!.day,
          );
           final yesterday = today.subtract(const Duration(days: 1));
           if(lastCompletionDate.isBefore(yesterday)){
               item.streak = 0;
           }
        }
      }
    });
  }

  // Handles completing a task or habit
  void _toggleCompletion(TrackableItem item) {
    setState(() {
      if (!item.isCompletedToday) {
        final now = DateTime.now();
        item.isCompletedToday = true;
        
        if (item.type == ItemType.habit) {
          final today = DateTime(now.year, now.month, now.day);
          final yesterday = today.subtract(const Duration(days: 1));
          
          if (item.lastCompleted != null) {
            final lastCompletionDate = DateTime(
              item.lastCompleted!.year,
              item.lastCompleted!.month,
              item.lastCompleted!.day,
            );
            if(lastCompletionDate.isAtSameMomentAs(yesterday)) {
                item.streak++;
            } else if (!lastCompletionDate.isAtSameMomentAs(today)) {
                item.streak = 1; // Start a new streak
            }
          } else {
             item.streak = 1; // First completion
          }
        }
        item.lastCompleted = now;
        _history.insert(0, CompletionRecord(name: item.name, completionDate: now, type: item.type));
      }
    });
  }

  // Adds a new item to the list
  void _addItem(String name, ItemType type) {
    if (name.isNotEmpty) {
      setState(() {
        _items.add(
          TrackableItem(
            id: generateId(),
            name: name,
            type: type,
          ),
        );
      });
      Navigator.of(context).pop();
    }
  }

  // Deletes an item
  void _deleteItem(String id) {
    setState(() {
      _items.removeWhere((item) => item.id == id);
    });
  }

  // Shows the dialog to add a new item
  void _showAddItemDialog() {
    final nameController = TextEditingController();
    var selectedType = ItemType.task;

    showDialog(
      context: context,
      builder: (context) {
        return StatefulBuilder(
          builder: (context, setDialogState) {
            return AlertDialog(
              title: const Text('Add New'),
              content: Column(
                mainAxisSize: MainAxisSize.min,
                children: [
                  TextField(
                    controller: nameController,
                    autofocus: true,
                    decoration: const InputDecoration(labelText: 'Name'),
                  ),
                  const SizedBox(height: 20),
                  SegmentedButton<ItemType>(
                    segments: const [
                      ButtonSegment(
                        value: ItemType.task,
                        label: Text('Task'),
                        icon: Icon(Icons.check_circle_outline),
                      ),
                      ButtonSegment(
                        value: ItemType.habit,
                        label: Text('Habit'),
                        icon: Icon(Icons.local_fire_department_outlined),
                      ),
                    ],
                    selected: {selectedType},
                    onSelectionChanged: (Set<ItemType> newSelection) {
                      setDialogState(() {
                        selectedType = newSelection.first;
                      });
                    },
                  ),
                ],
              ),
              actions: [
                TextButton(
                  onPressed: () => Navigator.of(context).pop(),
                  child: const Text('Cancel'),
                ),
                ElevatedButton(
                  onPressed: () => _addItem(nameController.text, selectedType),
                  child: const Text('Add'),
                ),
              ],
            );
          },
        );
      },
    );
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text("Today's Focus"),
        actions: [
          IconButton(
            icon: const Icon(Icons.history),
            onPressed: () {
              Navigator.of(context).push(
                MaterialPageRoute(
                  builder: (context) => HistoryScreen(history: _history),
                ),
              );
            },
          ),
        ],
      ),
      body: _items.isEmpty
          ? const Center(
              child: Text(
                'No tasks or habits yet.\nTap "+" to add one!',
                textAlign: TextAlign.center,
                style: TextStyle(color: Colors.grey, fontSize: 18),
              ),
            )
          : ListView.builder(
              padding: const EdgeInsets.all(8.0),
              itemCount: _items.length,
              itemBuilder: (context, index) {
                final item = _items[index];
                return _buildItemCard(item);
              },
            ),
      floatingActionButton: FloatingActionButton(
        onPressed: _showAddItemDialog,
        child: const Icon(Icons.add),
      ),
    );
  }

  // Widget for displaying a single task or habit
  Widget _buildItemCard(TrackableItem item) {
    final isHabit = item.type == ItemType.habit;
    final icon = isHabit
        ? Icons.local_fire_department_outlined
        : Icons.check_circle_outline;
    final activeColor = isHabit ? Colors.orangeAccent : Colors.tealAccent;

    return Dismissible(
      key: Key(item.id),
      direction: DismissDirection.endToStart,
      onDismissed: (_) => _deleteItem(item.id),
      background: Container(
        color: Colors.redAccent,
        alignment: Alignment.centerRight,
        padding: const EdgeInsets.symmetric(horizontal: 20),
        child: const Icon(Icons.delete, color: Colors.white),
      ),
      child: Card(
        margin: const EdgeInsets.symmetric(vertical: 8.0),
        child: ListTile(
          contentPadding: const EdgeInsets.symmetric(horizontal: 16, vertical: 8),
          leading: Icon(
            icon,
            color: item.isCompletedToday ? activeColor : Colors.grey,
          ),
          title: Text(
            item.name,
            style: TextStyle(
              decoration: item.isCompletedToday
                  ? TextDecoration.lineThrough
                  : TextDecoration.none,
              color: item.isCompletedToday ? Colors.grey : Colors.white,
            ),
          ),
          subtitle: Text(
            isHabit ? 'Habit' : 'Task',
            style: const TextStyle(color: Colors.grey, fontSize: 12),
          ),
          trailing: Row(
            mainAxisSize: MainAxisSize.min,
            children: [
              if (isHabit && item.streak > 0)
                Chip(
                  avatar: Icon(Icons.whatshot, color: Colors.orangeAccent[100], size: 16),
                  label: Text('${item.streak}'),
                  backgroundColor: Colors.black26,
                  padding: EdgeInsets.zero,
                ),
              const SizedBox(width: 12),
              IconButton(
                icon: Icon(
                  item.isCompletedToday
                      ? Icons.check_box
                      : Icons.check_box_outline_blank,
                  color: item.isCompletedToday ? activeColor : Colors.grey,
                  size: 28,
                ),
                onPressed: () => _toggleCompletion(item),
              ),
            ],
          ),
        ),
      ),
    );
  }
}

// The screen that displays the completion history
class HistoryScreen extends StatelessWidget {
  final List<CompletionRecord> history;
  const HistoryScreen({super.key, required this.history});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Completion History'),
      ),
      body: history.isEmpty
          ? const Center(
              child: Text(
                'No completed items yet.',
                style: TextStyle(color: Colors.grey, fontSize: 18),
              ),
            )
          : ListView.builder(
              padding: const EdgeInsets.all(8.0),
              itemCount: history.length,
              itemBuilder: (context, index) {
                final record = history[index];
                final isHabit = record.type == ItemType.habit;
                final icon = isHabit
                    ? Icons.local_fire_department_outlined
                    : Icons.check_circle_outline;
                return Card(
                  margin: const EdgeInsets.symmetric(vertical: 4.0),
                  child: ListTile(
                    leading: Icon(icon, color: isHabit ? Colors.orangeAccent : Colors.tealAccent),
                    title: Text(record.name),
                    subtitle: Text(
                      DateFormat.yMMMd().add_jm().format(record.completionDate),
                      style: const TextStyle(color: Colors.grey, fontSize: 12),
                    ),
                  ),
                );
              },
            ),
    );
  }
}
