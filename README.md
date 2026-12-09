# Student Information Web Application

## 1. Project Description

This is a simple web application developed using Python Flask. It displays student information and course details.

## 2. Technologies Used

- Python
- Flask
- Git
- GitHub
- Docker

## 3. Prerequisites

- Python 3.11
- Git
- GitHub account
- Docker Desktop
- Visual Studio Code

## 4. Installation

Clone the repository:

```bash
git clone https://github.com/biswobhusanroutray80-afk/student-app.git
```

Move into the project directory:

```bash
cd student-app
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the application:

```bash
python app.py
```

Open http://localhost:5000 in your browser.

## 5. Git Commands Used

```bash
git init
git config --global user.name "Biswabhusan Routray"
git config --global user.email "biswobhusanroutray@gmail.com"
git status
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin REPOSITORY_URL
git push -u origin main
git checkout -b feature/add-course
git push -u origin feature/add-course
git checkout main
git pull origin main
```

## 6. Docker Commands

Build image:

```bash
docker build -t student-app:v1 .
```

View images:

```bash
docker images
```

Run container:

```bash
docker run -d -p 5000:5000 --name student-container student-app:v1
```

View containers:

```bash
docker ps
```

View logs:

```bash
docker logs student-container
```

Stop container:

```bash
docker stop student-container
```

Restart container:

```bash
docker start student-container
```

Remove container:

```bash
docker rm student-container
```

## 7. Application Testing

Home page:

http://localhost:5000

Course page:

http://localhost:5000/course

Both pages display the expected application information.

## 8. Conclusion

The Student Information Web Application was developed using Python Flask. Git and GitHub were used for version control and collaboration. Docker was used to build an image and run the application inside a container.