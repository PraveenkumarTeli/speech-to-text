# Speech to Text (Hindi + English, Real-Time)

A real-time Speech-to-Text web application built using Flask and MySQL. The application allows users to convert spoken Hindi and English into text using their microphone.

The recognized words appear live on the screen, with interim results displayed in grey and final results displayed in black. Users can save transcripts to a MySQL database and manage them through a dashboard.

## Live Demo

Try the deployed application:

https://speech-to-text-n2i2.onrender.com

## GitHub Repository

https://github.com/PraveenkumarTeli/speech-to-text

## Features

- Real-time speech recognition
- Hindi and English language support
- Live interim and final transcription results
- Save transcripts to MySQL database
- Search saved transcripts
- Create, read, update, and delete transcripts
- REST API for transcription management
- Responsive web interface
- Supports Chrome and Edge browsers

## Technology Stack

### Backend
- Python
- Flask
- Flask-SQLAlchemy
- PyMySQL
- Gunicorn

### Database
- MySQL
- UTF-8 (`utf8mb4`) support for Hindi and Devanagari text

### Frontend
- HTML
- CSS
- JavaScript
- Web Speech API

## Run Locally

### 1. Clone the repository

```bash
git clone https://github.com/PraveenkumarTeli/speech-to-text.git
cd speech-to-text
```

### 2. Create a virtual environment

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

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure MySQL

Make sure MySQL is installed and running.

Execute the database schema:

```bash
mysql -u root -p < schema.sql
```

The database and tables will be created according to the schema.

### 5. Configure environment variables

Copy `.env.example` to `.env`.

**Windows:**

```bash
copy .env.example .env
```

**Linux / macOS:**

```bash
cp .env.example .env
```

Update the `DATABASE_URL` in the `.env` file with your MySQL credentials.

Example:

```env
DATABASE_URL=mysql+pymysql://USER:PASSWORD@HOST:PORT/DB_NAME?charset=utf8mb4
```

Replace the values with your actual database details.

Do not upload your `.env` file or database credentials to GitHub.

### 6. Run the application

```bash
python app.py
```

Open the application in your browser:

http://localhost:5000

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/transcriptions?q=` | List and search transcripts |
| POST | `/api/transcriptions` | Create a transcript |
| GET | `/api/transcriptions/:id` | Retrieve a transcript |
| PUT | `/api/transcriptions/:id` | Update a transcript |
| DELETE | `/api/transcriptions/:id` | Delete a transcript |

### Example POST Request

```json
{
  "text": "Hello, this is a speech-to-text application.",
  "language": "en-IN"
}
```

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

Configure the `DATABASE_URL` environment variable in the Render dashboard with your MySQL database connection string.

For a remote MySQL database, configure SSL according to your database provider's requirements.

The deployed application uses HTTPS, which is required for microphone access.

## Language Support

- `hi-IN` – Hindi speech recognition, including English words mixed into Hindi speech.
- `en-IN` – Indian English speech recognition, suitable for English and Hinglish spoken in English.

## How It Works

1. The user selects a language.
2. The browser requests microphone permission.
3. The Web Speech API recognizes speech.
4. Interim and final transcription results are displayed.
5. The user can save the transcript.
6. Flask processes the request and stores the transcript in MySQL.
7. The dashboard allows users to search, edit, and delete saved transcripts.

## Limitations

- Speech recognition requires an internet connection.
- Chrome and Edge are recommended for better Web Speech API support.
- Microphone access requires HTTPS when deployed.
- Recognition accuracy depends on pronunciation, background noise, and the browser's speech recognition service.
- Speech recognition is handled by the browser's Web Speech API and may use Google's speech recognition service.
- The application may take some time to start after inactivity depending on the hosting plan.

## Future Enhancements

- Download transcripts as TXT or PDF
- Add user authentication
- Support additional languages
- Improve transcript organization and filtering
- Add timestamps to recognized speech
  
## Troubleshooting

- If the microphone is not working, check browser microphone permissions.
- Use HTTPS for the deployed application to enable microphone access.
- If speech recognition does not start, try using Google Chrome or Microsoft Edge.
- Make sure you have an active internet connection.
- If transcripts are not saving, verify the MySQL database connection.
## Author

Praveenkumar Teli

Computer Science Engineering Student
