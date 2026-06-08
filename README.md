# Sketch Force AI - Forensic Face Matching System

Sketch Force AI is a modern desktop forensic face matching application. It features a JavaFX 21 front-end interface integrated with an AWS Rekognition & S3 facial indexing back-end. The application allows users to sign in, upload sketches, compare faces, and retrieve matching records from a secure identity database.

---

## 🚀 Key Features

*   **Secure Direct Login**: SQLite-based authentication with bypassed OTP logic for streamlined local execution.
*   **JavaFX 21 Desktop GUI**: Clean, visual interface featuring custom dashboards, splash screens, and sketch handlers.
*   **AWS Rekognition Integration**: Leverages AWS face indexing and matching collections (utilizing the `ForensicAi_facematch` module).
*   **AWS S3 Storage**: Seamless upload and retrieval of sketches and matches from cloud storage.
*   **Apple Silicon (ARM64) Compatibility**: Bundled with a compatible Apple Silicon SQLite JDBC driver (`3.32.3.3`).

---

## 🛠️ Architecture & Technologies

*   **Frontend**: JavaFX 21, FXML layouts, Swing components
*   **Database**: SQLite (local authentication)
*   **Back-end Services**: AWS Java SDK 1.11.x, Amazon S3, Amazon Rekognition
*   **Dependency Management**: NetBeans build framework and Maven (`pom.xml`)

---

## 📦 Prerequisites

Before running the application, make sure you have the following installed on your system:

1.  **JDK 21** or later (Oracle JDK or OpenJDK)
2.  **JavaFX SDK 21.0.1** (extracted locally inside the project folder)
3.  **AWS Account** (with Rekognition Collection and S3 bucket configured)

---

## 🔧 Setup & Configuration

### 1. Local Database
The local credentials database is stored in `login.sqlite`. The application is pre-configured with the following credentials:
*   **Username (Email)**: `vsreevanth@gmail.com`
*   **Password**: `Sreevanth`

### 2. AWS Credentials
To use the face matching back-end, create an AWS credentials file containing your access keys. The application expects this file to be placed at:
`ForensicAi_project/ForensicAI v2/src/forensicai/v2/elements/credentials`

Format:
```ini
[default]
aws_access_key_id = YOUR_AWS_ACCESS_KEY_ID
aws_secret_access_key = YOUR_AWS_SECRET_ACCESS_KEY
```
*(Note: This file is excluded from Git tracking via `.gitignore` to prevent leaking keys.)*

---

## 🖥️ How to Run the Application

Navigate to the project subdirectory in your terminal and launch using the JavaFX module path:

```bash
# Navigate to project directory
cd "ForensicAi_project/ForensicAI v2"

# Run the compiled JAR with JavaFX runtime
java --module-path "../javafx-sdk-21.0.1/lib" \
     --add-modules javafx.controls,javafx.fxml,javafx.swing,javafx.media,javafx.web \
     -jar "dist/ForensicAi v2.jar"
```

---

## 🔨 How to Compile and Rebuild

If you make modifications to the source code or FXML files:

```bash
# 1. Compile the Java files
javac --module-path "../javafx-sdk-21.0.1/lib" \
      --add-modules javafx.controls,javafx.fxml,javafx.swing,javafx.media,javafx.web \
      -cp "dist/lib/*" \
      -d build/classes \
      src/forensicai/v2/*.java

# 2. Copy the FXML resources to the build directory
cp src/forensicai/v2/*.fxml build/classes/forensicai/v2/

# 3. Update the packaged application JAR file
jar uf "dist/ForensicAi v2.jar" -C build/classes forensicai/v2
```

---

## 📂 Project Structure

```
.
├── .gitignore
├── README.md
└── ForensicAi_project
    ├── ForensicAI v2           # Main JavaFX GUI application
    │   ├── src/                # Java source and FXML files
    │   ├── build/              # Output directory for compiled class files
    │   ├── dist/               # Distributed execution JAR and libraries
    │   └── login.sqlite        # Local SQLite database file
    ├── ForensicAi_facematch    # Maven-managed back-end module for AWS Rekognition
    └── Java Libraies(Part 1)   # Shared local JAR dependencies
```
