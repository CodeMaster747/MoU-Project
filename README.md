🌐 Web Programming Project

📌 Project Title

Industry Collaboration & MoU Impact Analysis System

⸻

📖 Project Description

A Ruby on Rails web application designed to manage Memorandums of Understanding (MoUs), track outcomes for each MoU, and comprehensively collect outcome feedback. It streamlines the tracking of industry collaborations by automatically updating MoU statuses, allowing batch dataset imports via Excel, and providing an interactive analytics dashboard.

⸻

🚀 Features

- **Comprehensive MoU Lifecycle Management**: Easily create, edit, delete, and view details of MOUs.
- **Outcome & Feedback Tracking**: Seamlessly add and monitor specific outcomes tied to MoUs, along with detailed qualitative feedback.
- **Automated Status Updates**: Real-time evaluation of MoU viability statuses (Pending, Active, Expired) dynamically calculated from validity dates.
- **Bulk Data Import Tool**: Robust functionality to rapidly ingest existing data via Excel (.xlsx) file uploads.
- **Advanced Analytics & Reporting**: Specialized dashboard equipped with interactive data visualizations and aggregated reporting charts.
- **Modern User Experience**: Highly responsive, partial-page loading functionality enabled by Hotwire for a fluid SPA-like feel.

⸻

🛠 Tech Stack

- **Backend Framework**: Ruby on Rails (~> 8.1.2)
- **Language**: Ruby 
- **Database**: SQLite3
- **Frontend Architecture**: Hotwire (Turbo-Rails & Stimulus), Importmap
- **Data Import**: Roo (Excel spreadsheet parsing)
- **Data Visualization**: Chartkick, Groupdate
- **Pagination**: Kaminari
- **Web Server**: Puma

⸻

⚙️ Installation & Setup

**Prerequisites:**
- Ruby (check `.ruby-version` for the specific requirement)
- Bundler (`gem install bundler`)
- SQLite3

**Setup Steps:**

1. Navigate to the project directory:
```bash
cd MoU-Project
```

2. Install Ruby dependencies:
```bash
bundle install
```

3. Initialize the database, run migrations, and inject initial seeding data:
```bash
bin/rails db:create db:migrate db:seed
```

4. Launch the local web server:
```bash
bin/rails server
```

5. Access the application by opening your web browser to: [http://localhost:3000/](http://localhost:3000/)

**Demo Working:**

- **Initial Data Import**: Navbar → Import → Import Default Dataset (consumes `data/Overall MoU list.xlsx`)
- **Manual Data Entry**: Navbar → MoUs → New MoU
- **Outcomes Tracking**: Open an existing MoU → Add Outcome
- **Feedback Collection**: Open an existing Outcome → Add Feedback
- **Analytics Visualization**: Navbar → Analytics to view graphical representations of the data

⸻

📂 Project Structure

```text
MoU-Project/
├── app/                  # Application core (Controllers, Models, Views, Helpers, JS)
├── bin/                  # CLI executables and binstubs (e.g., bin/rails)
├── config/               # Application routing, DB config, and environment settings
├── data/                 # Sample seed data files and templates (e.g., Excel files)
├── db/                   # Database schema, migration scripts, and seeds.rb
├── lib/                  # Custom application modules and extended libraries
├── public/               # Base static files (images, error pages)
├── storage/              # Active Storage local directory
├── test/                 # System and integration testing suites
├── Gemfile / .lock       # Ruby dependencies and version locking
└── README.md             # Project documentation
```

⸻

📜 License

This project is for academic purposes.
