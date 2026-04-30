# Spotify Clone - Full-Stack Music Streaming Application

A comprehensive music streaming platform built using the MERN stack, designed to offer a seamless experience for both listeners and creators. This project features robust role-based access control, secure authentication, and optimized media management.

## Features

- **Dual-Role Access Control:**
  - **Users:** Can browse, search, and stream music across the platform
  - **Artists:** Equipped with a dedicated dashboard to upload, manage, and track their music content

- **Secure Authentication:** Implemented using JWT (JSON Web Tokens) and managed via HTTP-only cookies for enhanced security

- **Data Protection:** Advanced password protection using bcrypt for industry-standard hashing

- **Media Management:** Integrated with ImageKit for high-performance image/media optimization and delivery

- **RESTful Architecture:** Scalable API design for handling users, playlists, and track metadata

- **Session Management:** Secure session handling using cookie-parser and server-side logic

## Tech Stack

| Category | Technologies |
|----------|-------------|
| Frontend | React.js, Tailwind CSS |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| Authentication | JWT, bcrypt, Cookie Parser |
| Media | ImageKit |
| DevOps/Tools | Git, GitHub, Dotenv |

## Project Structure

Based on the repository layout, the project is organized as follows:


├── node_modules/     # Backend dependencies
├── src/              # Source code (Controllers, Routes, Models, Middleware)
├── .env              # Sensitive environment variables (Database URIs, API Keys)
├── .gitignore        # Specifies files for Git to ignore
├── package.json      # Project metadata and scripts
├── server.js         # Main entry point for the Node.js server
└── README.md         # Project documentation

## Installation & Setup
### Clone the Repository
git clone https://github.com/payaljaiswalbdh/spotify_clone.git
cd spotify_clone


### Install Dependencies
npm install

### Environment Configuration
Create a .env file in the root directory and add the following:
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
IMAGEKIT_PUBLIC_KEY=your_key
IMAGEKIT_PRIVATE_KEY=your_key
IMAGEKIT_URL_ENDPOINT=your_endpoint

Run the Application
# Start the server
npm start

# Start in development mode (if nodemon is installed)
npm run dev


## What this formatting does on GitHub:

- **```bash** - Creates a code block with bash/shell syntax highlighting
- **```env** - Creates a code block with environment variable syntax highlighting
- **## Headers** - Creates large, bold section titles
- **### Subheaders** - Creates medium-sized section titles
- **- List items** - Creates bullet points
- ****Bold text**** - Makes text bold

## To add this to your README.md:

1. **Open your README.md file**
2. **Replace the existing Installation & Setup section** with the content above
3. **Save the file**
4. **Commit and push** to GitHub:
   ```bash
   git add README.md
   git commit -m "Update README with proper markdown formatting"
   git push
