
# MyProfile Website

## About

MyProfile is a personal portfolio website developed to showcase user profile, skills, projects and technical experience to public. It also includes an AI-powered chatbot to provide interactive assistance.

## Technologies Used

- Frontend: Angular, Tailwind CSS, TypeScript, HTML5, CSS3, 
- Backend: ASP.NET Core Web API, C#
- Database: Microsoft SQL Server (MSSQL), SQL
- Authentication: JWT
- AI Integration: Google Gemini AI
- Restful API: HTTP Client

## Main Features

- User need to insert their personalidentity number, password and country to login.
- If active, user need insert their OTP password to pass the second verification.
- User can manage and display their profile and portfolio information to public.
- User can use AI-powered chatbot to understand the website clearly.
- User can send Blue Tick request to Admin for verify their personal information is real or not.
- User can modify website languages according to their understanding.
- User can manage their profile visibility settings such as public or private.
- Admin can manage user account when they break some application rules.
- Admin can accept and reject the Blue Tick request from the user.
- User can modify their account settings efficiently, such as modify their password, active the second verification, delete their account permanently.

## Project Structure

```bash
MyProfile/
├── client/     # Angular frontend
└── server/     # ASP.NET Core backend
```

## How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/NicholasTan2001/mypro.git
cd MyProfile
```

### 2. Run the Frontend

```bash
cd client
npm install
ng serve
```

Open http://localhost:4200 in your browser.

### 3. Run the Backend

Open the server project using Visual Studio or VS Code.

Configure your database connection string and Gemini API key, then run:

```bash
dotnet restore
dotnet run
```

### 4. Database Setup

- Make sure Microsoft SQL Server is running.
- Configure the database connection string.
- Apply the Entity Framework Core migrations if required.

## Author

Nicholas Tan Kae Jer
