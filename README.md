# Speech to Text (Hindi + English, Real-Time)

A real-time Speech-to-Text web application built using Flask and MySQL. This application allows users to convert spoken Hindi and English into text using their microphone.

Recognized words appear live on the screen, with interim results displayed in grey and final results displayed in black. Users can save transcripts to a MySQL database and manage their transcription history through a dashboard with CRUD operations.

## Live Demo

Try the deployed application:

https://speech-to-text-n2i2.onrender.com

## GitHub Repository

https://github.com/PraveenkumarTeli/speech-to-text

## Features

- Real-time speech recognition
- Hindi and English language support
- Live interim and final transcription results
- Save transcripts to a MySQL database
- View transcription history
- Search saved transcripts
- Create, read, update, and delete transcripts
- REST API for transcription management
- Responsive web interface
- Supports Chrome and Microsoft Edge
- UTF-8 support for Hindi and Devanagari text

## Technology Stack

### Backend
- Python
- Flask
- Flask-SQLAlchemy
- PyMySQL
- Gunicorn

### Database
- MySQL
- `utf8mb4` character encoding

### Frontend
- HTML
- CSS
- JavaScript
- Browser Web Speech API

## Project Structure

```text
speech-to-text/
│
├── static/
│   ├── css/
│   ├── js/
│   └── ...
│
├── templates/
│   ├── home.html
│   └── ...
│
├── app.py
├── requirements.txt
├── schema.sql
├── .env.example
├── .gitignore
└── README.md
```

## Run Locally

Follow these steps to run the application on your computer.

### 1. Clone the Repository

```bash
git clone https://github.com/PraveenkumarTeli/speech-to-text.git
```

Navigate to the project directory:

```bash
cd speech-to-text
```

### 2. Create a Virtual Environment

**Windows:**

```bash
python -m venv venv
venv\Scripts\activate
```

**Linux / macOS:**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure MySQL

Make sure MySQL is installed and running.

Execute the database schema:

```bash
mysql -u root -p < schema.sql
```

Enter your MySQL password when prompted.

The database and tables will be created according to the schema.

### 5. Configure Environment Variables

Copy `.env.example` to `.env`.

**Windows:**

```bash
copy .env.example .env
```

**Linux / macOS:**

```bash
cp .env.example .env
```

Open the `.env` file and configure your database connection.

Example:

```env
DATABASE_URL=mysql+pymysql://USER:PASSWORD@HOST:PORT/DB_NAME?charset=utf8mb4
```

Replace the placeholder values with your actual MySQL database details.

**Security:** Do not upload your `.env` file or database credentials to GitHub.

### 6. Run the Application

```bash
python app.py
```

Open the application in your browser:

http://localhost:5000

## API Documentation

The application provides REST API endpoints to manage transcription records.

### API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/transcriptions` | List all transcripts |
| GET | `/api/transcriptions?q=hello` | Search transcripts |
| POST | `/api/transcriptions` | Create a transcript |
| GET | `/api/transcriptions/<id>` | Retrieve a transcript |
| PUT | `/api/transcriptions/<id>` | Update a transcript |
| DELETE | `/api/transcriptions/<id>` | Delete a transcript |

### 1. Create a Transcript

**Endpoint:**

```http
POST /api/transcriptions
Content-Type: application/json
```

**Request Body:**

```json
{
  "text": "Hello, this is a speech-to-text application.",
  "language": "en-IN"
}
```

This request creates a new transcription record.

### 2. List Transcripts

**Endpoint:**

```http
GET /api/transcriptions
```

This endpoint retrieves the saved transcription records.

### 3. Search Transcripts

**Endpoint:**

```http
GET /api/transcriptions?q=hello
```

This endpoint searches for transcripts matching the provided query.

### 4. Retrieve a Transcript

**Endpoint:**

```http
GET /api/transcriptions/1
```

Replace `1` with the ID of the transcript you want to retrieve.

### 5. Update a Transcript

**Endpoint:**

```http
PUT /api/transcriptions/1
Content-Type: application/json
```

**Request Body:**

```json
{
  "text": "Updated transcript text.",
  "language": "en-IN"
}
```

This request updates the selected transcription record.

### 6. Delete a Transcript

**Endpoint:**

```http
DELETE /api/transcriptions/1
```

Replace `1` with the ID of the transcript you want to delete.

**Note:** API request formats and response structures should match the implementation in `app.py`.

## Deployment

The application is deployed using Render.

### Deployment Configuration

**Build Command:**

```bash
pip install -r requirements.txt
```

**Start Command:**

```bash
gunicorn app:app
```

### Environment Variables

Configure the following environment variable in the Render dashboard:

```env
DATABASE_URL=mysql+pymysql://USER:PASSWORD@HOST:PORT/DB_NAME?charset=utf8mb4
```

Replace the values with your remote MySQL database credentials.

For a remote MySQL database, configure SSL according to your database provider's requirements.

The deployed application uses HTTPS, which is required for microphone access in supported browsers.

## Language Support

The application supports speech recognition using language settings available through the browser's Web Speech API.

| Language Code | Description |
|---|---|
| `hi-IN` | Hindi speech recognition, including English words mixed into Hindi speech |
| `en-IN` | Indian English speech recognition, suitable for English and Hinglish spoken in English |

Recognition accuracy may vary depending on pronunciation, background noise, microphone quality, and the browser's speech recognition service.

## How It Works

1. The user opens the application.
2. The user selects a language.
3. The browser requests microphone permission.
4. The Web Speech API recognizes the user's speech.
5. Interim and final transcription results are displayed on the screen.
6. The user can save the recognized text.
7. Flask processes the request.
8. The transcript is stored in the MySQL database.
9. The dashboard displays saved transcription history.
10. Users can search, edit, and delete saved transcripts.

## Limitations

- Speech recognition requires an internet connection.
- Google Chrome and Microsoft Edge are recommended.
- Microphone access requires HTTPS when deployed.
- Recognition accuracy depends on pronunciation, background noise, and microphone quality.
- Speech recognition is handled by the browser's Web Speech API and may use Google's speech recognition service.
- The application may take some time to start after inactivity depending on the hosting plan.
- Browser speech recognition availability and behavior may vary across browsers and devices.

## Troubleshooting

### Microphone Is Not Working

- Check whether microphone permission is enabled in your browser.
- Make sure the correct microphone is selected.
- Use HTTPS for the deployed application.
- Try Google Chrome or Microsoft Edge.

### Speech Recognition Is Not Starting

- Check your internet connection.
- Make sure your browser supports the Web Speech API.
- Refresh the application and allow microphone access.

### Transcripts Are Not Saving

- Verify that the MySQL database is running.
- Check the `DATABASE_URL` environment variable.
- Confirm that the database credentials are correct.
- Check the application logs for database connection errors.

### Hindi Text Is Displayed Incorrectly

- Ensure the MySQL database uses `utf8mb4`.
- Verify that the database and table character sets support Devanagari text.

## Future Enhancements

- Download transcripts as TXT or PDF
- Add user authentication
- Support additional languages
- Improve transcript organization and filtering
- Add timestamps to recognized speech
- Add advanced transcription search

## Author

**Praveenkumar Teli**

Computer Science Engineering Student
