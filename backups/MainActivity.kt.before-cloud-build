package com.auren.tasks

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp

private val Background = Color(0xFF0D0D18)
private val CardColor = Color(0xFF19192B)
private val Accent = Color(0xFF9875F5)

data class Task(
    val id: Int,
    val title: String,
    val completed: Boolean = false
)

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent { AurenTasksApp() }
    }
}

@Composable
fun AurenTasksApp() {
    var selectedTab by remember { mutableIntStateOf(0) }
    var showDialog by remember { mutableStateOf(false) }
    var newTask by remember { mutableStateOf("") }

    val tasks = remember {
        mutableStateListOf(
            Task(1, "Organizzare la giornata"),
            Task(2, "Completare un progetto"),
            Task(3, "Controllare le scadenze")
        )
    }

    MaterialTheme(
        colorScheme = darkColorScheme(
            primary = Accent,
            background = Background,
            surface = CardColor
        )
    ) {
        Scaffold(
            containerColor = Background,
            topBar = {
                CenterAlignedTopAppBar(
                    title = {
                        Text(
                            "AUREN TASKS",
                            fontWeight = FontWeight.Bold,
                            letterSpacing = 2.sp
                        )
                    },
                    colors = TopAppBarDefaults.centerAlignedTopAppBarColors(
                        containerColor = Background,
                        titleContentColor = Color.White
                    )
                )
            },
            floatingActionButton = {
                FloatingActionButton(
                    onClick = { showDialog = true },
                    containerColor = Accent
                ) {
                    Text("+", fontSize = 28.sp, color = Color.White)
                }
            },
            bottomBar = {
                NavigationBar(containerColor = CardColor) {
                    NavigationBarItem(
                        selected = selectedTab == 0,
                        onClick = { selectedTab = 0 },
                        icon = { Text("⌂") },
                        label = { Text("Home") }
                    )
                    NavigationBarItem(
                        selected = selectedTab == 1,
                        onClick = { selectedTab = 1 },
                        icon = { Text("☷") },
                        label = { Text("Attività") }
                    )
                }
            }
        ) { padding ->
            Column(
                Modifier.fillMaxSize()
                    .padding(padding)
                    .padding(20.dp)
            ) {
                if (selectedTab == 0) {
                    val completed = tasks.count { it.completed }

                    Text(
                        "Benvenuto su AUREN.",
                        color = Color.White,
                        fontSize = 25.sp,
                        fontWeight = FontWeight.Bold
                    )
                    Spacer(Modifier.height(8.dp))
                    Text(
                        "Organizza le tue idee e raggiungi i tuoi obiettivi.",
                        color = Color.LightGray
                    )
                    Spacer(Modifier.height(22.dp))

                    Card(
                        colors = CardDefaults.cardColors(
                            containerColor = CardColor
                        ),
                        shape = RoundedCornerShape(20.dp)
                    ) {
                        Column(Modifier.padding(22.dp)) {
                            Text(
                                "PROGRESSO ATTIVITÀ",
                                color = Accent,
                                fontWeight = FontWeight.Bold
                            )
                            Spacer(Modifier.height(12.dp))
                            Text(
                                "$completed / ${tasks.size}",
                                color = Color.White,
                                fontSize = 34.sp,
                                fontWeight = FontWeight.Bold
                            )
                            LinearProgressIndicator(
                                progress = {
                                    if (tasks.isEmpty()) 0f
                                    else completed.toFloat() / tasks.size
                                },
                                modifier = Modifier.fillMaxWidth(),
                                color = Accent
                            )
                        }
                    }

                    Spacer(Modifier.height(24.dp))
                    Text(
                        "Le tue attività",
                        color = Color.White,
                        fontSize = 20.sp,
                        fontWeight = FontWeight.Bold
                    )
                    Spacer(Modifier.height(12.dp))

                    tasks.take(3).forEach { task ->
                        TaskCard(task)
                        Spacer(Modifier.height(8.dp))
                    }

                    TextButton(onClick = { selectedTab = 1 }) {
                        Text("Visualizza tutte le attività →")
                    }
                } else {
                    Text(
                        "Le mie attività",
                        color = Color.White,
                        fontSize = 25.sp,
                        fontWeight = FontWeight.Bold
                    )
                    Text(
                        "${tasks.size} attività create",
                        color = Color.LightGray
                    )
                    Spacer(Modifier.height(16.dp))

                    LazyColumn(
                        verticalArrangement = Arrangement.spacedBy(10.dp)
                    ) {
                        items(tasks, key = { it.id }) { task ->
                            Row(
                                verticalAlignment = Alignment.CenterVertically
                            ) {
                                Checkbox(
                                    checked = task.completed,
                                    onCheckedChange = {
                                        val index = tasks.indexOf(task)
                                        if (index >= 0) {
                                            tasks[index] = task.copy(
                                                completed = it
                                            )
                                        }
                                    }
                                )
                                TaskCard(task)
                            }
                        }
                    }
                }
            }

            if (showDialog) {
                AlertDialog(
                    onDismissRequest = { showDialog = false },
                    title = { Text("Nuova attività") },
                    text = {
                        OutlinedTextField(
                            value = newTask,
                            onValueChange = { newTask = it },
                            label = { Text("Nome attività") },
                            singleLine = true
                        )
                    },
                    confirmButton = {
                        TextButton(onClick = {
                            if (newTask.isNotBlank()) {
                                tasks.add(
                                    Task(
                                        (tasks.maxOfOrNull { it.id } ?: 0) + 1,
                                        newTask.trim()
                                    )
                                )
                                newTask = ""
                                showDialog = false
                            }
                        }) {
                            Text("Aggiungi")
                        }
                    },
                    dismissButton = {
                        TextButton(onClick = {
                            showDialog = false
                            newTask = ""
                        }) {
                            Text("Annulla")
                        }
                    },
                    containerColor = CardColor
                )
            }
        }
    }
}

@Composable
fun TaskCard(task: Task) {
    Card(
        modifier = Modifier.fillMaxWidth(),
        colors = CardDefaults.cardColors(
            containerColor = CardColor
        ),
        shape = RoundedCornerShape(14.dp)
    ) {
        Text(
            text = if (task.completed) "✓  ${task.title}" else task.title,
            color = if (task.completed) Color.Gray else Color.White,
            modifier = Modifier.padding(16.dp),
            fontSize = 15.sp
        )
    }
}
