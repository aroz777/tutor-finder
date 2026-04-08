# TutorFinder

TutorFinder is a web and mobile application designed to connect students and parents with qualified tutors. It streamlines tutor searching, booking, and communication while ensuring trust, flexibility, and affordability.

## Features

- **Find Tutors**: Search for tutors based on subject, price range, and ratings
- **Book Sessions**: Schedule tutoring sessions at convenient times
- **User Dashboard**: Manage upcoming and past sessions
- **Secure Authentication**: Register and login securely
- **Responsive Design**: Works on desktop and mobile devices
- **Video Sessions**: Conduct real-time video sessions with screen sharing and chat

## Technology Stack

### Frontend
- **Framework**: React.js with Next.js
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **State Management**: React Context API / Redux
- **Real-time Communication**: Socket.io (client), WebRTC with SimplePeer

### Backend
- **Server**: Node.js with Express
- **Database**: MongoDB
- **Authentication**: JWT with encryption (GDPR-compliant)
- **API**: RESTful API
- **Real-time Server**: Socket.io for WebRTC signaling and chat

### Integrations
- **Payment Processing**: Stripe & PayPal
- **Notifications**: Email & SMS services (Twilio)
- **File Storage**: AWS S3 / Google Cloud Storage
- **Deployment**: AWS / Vercel

### Development Methodology
- **Approach**: Agile development
- **Version Control**: Git
- **CI/CD**: GitHub Actions / Jenkins

## Getting Started

### Prerequisites

- Node.js 18.0.0 or later
- npm or yarn
- MongoDB (local or Atlas)

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/tutor-finder.git
   cd tutor-finder
   ```

2. Install dependencies:
   ```bash
   npm install
   # or
   yarn install
   ```

3. Set up environment variables:
   ```bash
   cp .env.example .env.local
   # Edit .env.local with your configuration
   ```

4. Run the development server:
   ```bash
   npm run dev
   # or
   yarn dev
   ```

5. Open [http://localhost:3000](http://localhost:3000) in your browser to see the application.

## Project Structure

```
tutor-finder/
├── public/             # Static files
├── src/
│   ├── app/            # Next.js App Router
│   │   ├── auth/       # Authentication pages
│   │   ├── dashboard/  # Dashboard pages
│   │   ├── tutors/     # Tutor listing and profiles
│   │   ├── layout.tsx  # Root layout
│   │   └── page.tsx    # Home page
│   ├── components/     # Reusable components
│   │   ├── layout/     # Layout components
│   │   └── ui/         # UI components
│   ├── lib/            # Utility functions and libraries
│   ├── api/            # API routes and handlers
│   ├── models/         # MongoDB models
│   ├── services/       # Business logic services
│   └── utils/          # Helper utilities
├── server/             # Backend Node.js server
│   ├── controllers/    # API controllers
│   ├── models/         # MongoDB schemas
│   ├── routes/         # API routes
│   ├── middleware/     # Express middleware
│   └── utils/          # Server utilities
└── package.json        # Project dependencies
```

## Future Enhancements

- Enhance the video session with recording capabilities
- Add whiteboard functionality to video sessions
- Implement real-time messaging between students and tutors
- Add payment processing for booking sessions
- Develop a review and rating system for tutors
- Create a mobile app using React Native
- Implement AI-based tutor matching

## Video Meeting Sessions

The application includes a full-featured video meeting system for tutoring sessions:

### Features

- **Real-time Video Chat**: Connect tutors and students with video
- **Audio Controls**: Mute/unmute microphone
- **Video Controls**: Turn camera on/off
- **Screen Sharing**: Share screen for presentations and demonstrations
- **Text Chat**: Send messages during the session
- **Participant Management**: See who is in the session

### How It Works

1. When a session is scheduled, it automatically creates a meeting room
2. Both the tutor and student can join the session from their dashboard
3. The meeting starts when both participants have joined
4. WebRTC technology provides peer-to-peer communication for low latency
5. Socket.io manages the signaling and room coordination

### Technical Implementation

- Uses WebRTC for peer-to-peer video/audio streaming
- SimplePeer library simplifies WebRTC implementation
- Socket.io handles signaling between peers
- Custom session authorization ensures only valid participants can join

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is licensed under the MIT License - see the LICENSE file for details.
