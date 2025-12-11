# Task Tracker CLI

A simple and efficient command-line task management application built with Rust. Track your tasks, update their status, and stay organized directly from your terminal.

## Features

- ✅ **Add Tasks** - Create new tasks with titles and optional descriptions
- 📝 **Update Tasks** - Modify task titles and descriptions
- 🗑️ **Delete Tasks** - Remove tasks you no longer need
- 🔄 **Status Management** - Mark tasks as todo, in-progress, or done
- 📋 **List & Filter** - View all tasks or filter by status
- 💾 **Persistent Storage** - Tasks are saved in JSON format
- 🎨 **Pretty Output** - Clean, formatted table display

## Installation

### Prerequisites

- [Rust](https://www.rust-lang.org/tools/install) (1.70 or higher)
- Cargo (comes with Rust)

### Build from Source

1. Clone the repository:

```bash
git clone https://github.com/yourusername/task-tracker-cli.git
cd task-tracker-cli
```

2. Build the project:

```bash
cargo build --release
```

3. The binary will be available at `target/release/task-tracker`

### Optional: Add to PATH

To use `task-tracker` from anywhere, add the binary to your PATH or copy it to a directory in your PATH:

**Linux/macOS:**

```bash
sudo cp target/release/task-tracker /usr/local/bin/
```

**Windows:**

```powershell
# Copy to a directory in your PATH, or add target/release to your PATH
```

## Usage

### Add a Task

```bash
# Add a task with just a title
task-tracker add "Buy groceries"

# Add a task with a title and description
task-tracker add "Buy groceries" "Milk, eggs, and bread"
```

### Update a Task

```bash
# Update the title
task-tracker update 1 --title "Buy groceries and cook"

# Update the description
task-tracker update 1 --desc "Milk, eggs, bread, and vegetables"

# Update both title and description
task-tracker update 1 --title "New title" --desc "New description"
```

### Change Task Status

```bash
# Mark a task as in-progress
task-tracker mark-in-progress 1

# Mark a task as done
task-tracker mark-done 1
```

### List Tasks

```bash
# List all tasks
task-tracker list

# List only done tasks
task-tracker list done

# List only todo tasks
task-tracker list todo

# List only in-progress tasks
task-tracker list in-progress
```

### Delete a Task

```bash
task-tracker delete 1
```

### Help

```bash
task-tracker help
# or
task-tracker --help
```

## Project Structure

```
task-tracker/
├── src/
│   ├── main.rs              # CLI entry point and argument parsing
│   ├── lib.rs               # Library root
│   ├── types.rs             # Task and Status type definitions
│   ├── storage.rs           # JSON file storage operations
│   └── operations/          # Task operation modules
│       ├── mod.rs
│       ├── add.rs           # Add task functionality
│       ├── update.rs        # Update task functionality
│       ├── delete.rs        # Delete task functionality
│       ├── status.rs        # Status change functionality
│       └── list.rs          # List and filter functionality
├── tests/                   # Integration tests
│   ├── add_tests.rs
│   ├── update_tests.rs
│   ├── delete_tests.rs
│   ├── status_tests.rs
│   ├── list_tests.rs
│   └── storage_tests.rs
├── Cargo.toml               # Project dependencies and metadata
├── Cargo.lock               # Dependency lock file
└── README.md                # This file
```

## Dependencies

- **serde** - Serialization/deserialization framework
- **serde_json** - JSON support for serde
- **chrono** - Date and time handling
- **prettytable-rs** - Terminal table formatting

## Data Storage

Tasks are stored in a JSON file located at:

- **Linux/macOS:** `~/.task-tracker/tasks.json`
- **Windows:** `%USERPROFILE%\.task-tracker\tasks.json`

The file is created automatically on first use.

## Running Tests

```bash
# Run all tests
cargo test

# Run tests with output
cargo test -- --nocapture

# Run a specific test file
cargo test --test add_tests
```

## Development

### Building for Development

```bash
cargo build
```

### Running in Development Mode

```bash
cargo run -- add "Test task"
cargo run -- list
```

### Code Formatting

```bash
cargo fmt
```

### Linting

```bash
cargo clippy
```

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is open source and available under the [MIT License](LICENSE).

## Roadmap

- [ ] Add task priorities
- [ ] Add due dates
- [ ] Add task categories/tags
- [ ] Export tasks to different formats (CSV, Markdown)
- [ ] Add task search functionality
- [ ] Add task sorting options
- [ ] Interactive mode

## Author

Created with ❤️ using Rust

## Acknowledgments

- Built as a learning project to explore Rust CLI development
- Inspired by various task management tools
