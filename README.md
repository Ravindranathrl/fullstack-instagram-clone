# Full-Stack Instagram Clone

<p align="center">
  <img src="https://img.shields.io/badge/Java-17-red?style=for-the-badge&logo=java" />
  <img src="https://img.shields.io/badge/Spring_Boot-3.0.2-green?style=for-the-badge&logo=springboot" />
  <img src="https://img.shields.io/badge/React-18.2-blue?style=for-the-badge&logo=react" />
  <img src="https://img.shields.io/badge/Redux-4.2-purple?style=for-the-badge&logo=redux" />
  <img src="https://img.shields.io/badge/MySQL-8.0-orange?style=for-the-badge&logo=mysql" />
</p>

## 📋 Overview

A feature-rich, full-stack Instagram clone built with modern technologies. This project replicates Instagram's core functionalities including user authentication, posts, stories, reels, comments, likes, and social interactions. The application features a secure JWT-based authentication system, responsive UI, and real-time updates.

### 🌟 Key Features

**User Management**
- 🔐 Secure authentication with JWT tokens
- 👤 User registration and login
- 📝 Profile editing with photo upload
- 👥 Follow/Unfollow users
- 🔍 User search functionality

**Content Features**
- 📸 Create, edit, and delete posts
- 💬 Comment on posts with nested replies
- ❤️ Like/Unlike posts
- 💾 Save posts for later
- 📖 Instagram Stories with 24-hour expiry
- 🎬 Reels viewer with video support

**Social Interactions**
- 👤 View user profiles with post grids
- 📊 Follower and following lists
- 💡 Suggested users to follow
- 🔔 Real-time notifications

---

## 🏗 Architecture

### Project Structure

```
Full-stack-instagram-Clone/
│
├── 📂 client-instagram/          # Frontend Application
│   └── client/
│       ├── public/                # Static assets
│       ├── src/
│       │   ├── Components/        # React components
│       │   │   ├── Comment/       # Comment functionality
│       │   │   ├── Create/        # Content creation
│       │   │   ├── Post/          # Post components
│       │   │   ├── Story/         # Stories feature
│       │   │   ├── Sidebar/       # Navigation
│       │   │   └── SearchComponent/
│       │   ├── Pages/             # Route pages
│       │   │   ├── Auth/          # Authentication
│       │   │   ├── HomePage/      # Main feed
│       │   │   ├── Profile/       # User profiles
│       │   │   └── ReelViewer/    # Reels feature
│       │   ├── Redux/             # State management
│       │   │   ├── Auth/
│       │   │   ├── Post/
│       │   │   ├── Comment/
│       │   │   ├── User/
│       │   │   ├── Story/
│       │   │   ├── Reel/
│       │   │   └── Store/
│       │   └── Config/            # API & utilities
│       ├── package.json
│       └── tailwind.config.js
│
└── 📂 instagram-server/          # Backend API
    └── instagram/
        ├── src/main/java/com/zos/
        │   ├── config/            # Security & JWT config
        │   ├── controller/        # REST controllers
        │   ├── model/             # JPA entities
        │   ├── repository/        # Data access layer
        │   ├── services/          # Business logic
        │   ├── dto/               # Data transfer objects
        │   ├── security/          # JWT security
        │   └── exception/         # Exception handling
        ├── src/main/resources/
        │   └── application.properties
        └── pom.xml
```

---

## 🛠 Technology Stack

### Backend Technologies

| Technology | Version | Purpose |
|-----------|---------|---------|
| **Java** | 17 | Core programming language |
| **Spring Boot** | 3.0.2 | Application framework |
| **Spring Security** | Latest | Authentication & authorization |
| **Spring Data JPA** | Latest | ORM and database interaction |
| **JWT (JJWT)** | 0.11.1 | Token-based authentication |
| **MySQL** | 8.0+ | Relational database |
| **Maven** | Latest | Dependency management |

### Frontend Technologies

| Technology | Version | Purpose |
|-----------|---------|---------|
| **React** | 18.2.0 | UI library |
| **Redux** | 4.2.1 | State management |
| **Redux Thunk** | 2.4.2 | Async action handling |
| **React Router** | 6.8.2 | Client-side routing |
| **Axios** | 1.3.4 | HTTP client |
| **Chakra UI** | 2.5.1 | Component library |
| **Tailwind CSS** | 3.2.7 | Utility-first CSS |
| **Formik** | 2.2.9 | Form management |
| **Yup** | 1.0.2 | Form validation |
| **Cloudinary** | 1.35.0 | Image/video hosting |
| **React Insta Stories** | 2.4.2 | Stories feature |
| **Framer Motion** | 10.2.3 | Animations |
| **React Icons** | 4.8.0 | Icon library |

---

## 🔐 Authentication Flow

The application uses **JWT (JSON Web Tokens)** for secure authentication:

### Registration Process
```
User Registration → Password Encryption → Save to Database → Generate JWT Token → Return User Data
```

### Login Process
```
User Login → Validate Credentials → Generate JWT Token → Return Token + User Data → Store in LocalStorage
```

### Protected Routes
- JWT token sent in `Authorization` header: `Bearer <token>`
- `JwtValidationFilter` validates token on each request
- `JwtGeneratorFilter` generates token after successful authentication
- Token contains user email and expiration time

---

## 📊 Database Schema

### Core Entities

#### **User Entity**
```java
- id (Integer, Primary Key)
- username (String, Unique)
- email (String, Unique)
- password (String, Encrypted)
- name (String)
- mobile (String)
- website (String)
- bio (String)
- gender (String)
- image (String, Profile Picture URL)
- follower (Set<UserDto>)
- following (Set<UserDto>)
- stories (List<Story>)
- savedPost (List<Post>)
```

#### **Post Entity**
```java
- id (Integer, Primary Key)
- caption (String)
- image (String, URL)
- video (String, URL)
- location (String)
- createdAt (LocalDateTime)
- user (User, Many-to-One)
- likedByUsers (Set<UserDto>)
- comments (List<Comment>)
```

#### **Comment Entity**
```java
- id (Integer, Primary Key)
- content (String)
- createdAt (LocalDateTime)
- user (User, Many-to-One)
- post (Post, Many-to-One)
- likedByUsers (Set<UserDto>)
```

#### **Story Entity**
```java
- id (Integer, Primary Key)
- image (String, URL)
- caption (String)
- timestamp (LocalDateTime)
- user (User, Many-to-One)
```

#### **Reel Entity**
```java
- id (Integer, Primary Key)
- title (String)
- video (String, URL)
- user (User, Many-to-One)
```

### Relationships
- **User ↔ Post**: One-to-Many (User has many Posts)
- **User ↔ Story**: One-to-Many (User has many Stories)
- **Post ↔ Comment**: One-to-Many (Post has many Comments)
- **User ↔ User**: Many-to-Many (Followers/Following)
- **User ↔ Post**: Many-to-Many (Saved Posts)

---

## 🔌 API Endpoints

### Authentication
```
POST   /signup                    # Register new user
GET    /signin                    # User login (Basic Auth)
```

### User Management
```
GET    /api/users/id/{userId}     # Get user by ID
GET    /api/users/username/{username}  # Get user by username
GET    /api/users/req                  # Get authenticated user
PUT    /api/users/account/edit         # Update user profile
PUT    /api/users/follow/{followUserId} # Follow user
PUT    /api/users/unfollow/{followUserId} # Unfollow user
GET    /api/users/m/{userIds}          # Get multiple users
GET    /api/users/search                # Search users
```

### Posts
```
POST   /api/posts/create          # Create new post
GET    /api/posts/all             # Get all posts
GET    /api/posts/following/req   # Get posts from followed users
GET    /api/posts/{postId}        # Get specific post
DELETE /api/posts/delete/{postId} # Delete post
PUT    /api/posts/{postId}/save   # Save post
PUT    /api/posts/{postId}/unsave # Unsave post
PUT    /api/posts/{postId}/like   # Like post
PUT    /api/posts/{postId}/unlike # Unlike post
```

### Comments
```
POST   /api/comments/create/{postId}  # Create comment
PUT    /api/comments/like/{commentId} # Like comment
PUT    /api/comments/unlike/{commentId} # Unlike comment
DELETE /api/comments/delete/{commentId} # Delete comment
```

### Stories
```
POST   /api/stories/create        # Create story
GET    /api/stories/user/{userId} # Get user's stories
```

### Reels
```
POST   /api/reels/create          # Create reel
GET    /api/reels/all             # Get all reels
GET    /api/reels/user/{userId}   # Get user's reels
```

---

## 🎨 Frontend Features

### State Management (Redux)

The application uses Redux with separate reducers for:

1. **AuthReducer**: User authentication state
2. **PostReducer**: Posts data and operations
3. **UserReducer**: User profiles and interactions
4. **CommentReducer**: Comments management
5. **StoryReducer**: Stories data
6. **ReelReducer**: Reels functionality

### Key Components

**Sidebar** (`Sidebar.jsx`)
- Navigation menu with icons
- Links to Home, Search, Explore, Reels, Messages, Notifications, Create, Profile

**PostCard** (`PostCard.jsx`)
- Display post with image/video
- Like, comment, save actions
- User information and timestamp
- Comment preview

**Story Features**
- **StoryCircle**: Circular story thumbnails
- **StoryViewer**: Full-screen story view with progress bar
- **StoryProgress**: Auto-advance timer

**Create Post** (`CreatePostModal.jsx`)
- Image/video upload via Cloudinary
- Caption and location input
- Preview before posting

**Profile** (`Profile.jsx`)
- User information display
- Posts grid view
- Follower/Following counts
- Edit profile option

**Search** (`SearchComponent.jsx`)
- Real-time user search with debouncing
- User suggestions
- Search results display

---

## ⚙️ Configuration

### Backend Configuration

**`application.properties`**
```properties
# Server Configuration
server.port=5454

# Database Configuration
spring.datasource.url=jdbc:mysql://localhost:3306/instagram
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
spring.datasource.username=root
spring.datasource.password=your_password

# JPA Configuration
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.mvc.pathmatch.matching-strategy=ANT_PATH_MATCHER
```

**Environment Variables** (Recommended for production):
```bash
DB_HOST=localhost
DB_PORT=3306
DB_NAME=instagram
DB_USERNAME=root
DB_PASSWORD=your_password
```

### Frontend Configuration

**`src/Config/api.js`**
```javascript
export const BASE_URL = "http://localhost:5454"
```

**Cloudinary Setup**: Configure in `UploadToCloudinary.js` for image/video uploads

---

## 🚀 Installation & Setup

### Prerequisites

- **Java 17+** installed
- **Node.js 16+** and npm
- **MySQL 8.0+** installed and running
- **Maven** (included with most Java IDEs)

### Backend Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Full-stack-instagram-Clone/instagram-server/instagram
   ```

2. **Configure MySQL database**
   ```sql
   CREATE DATABASE instagram;
   ```

3. **Update database credentials**
   - Edit `src/main/resources/application.properties`
   - Set your MySQL username and password

4. **Build and run the application**
   ```bash
   # Using Maven
   ./mvnw clean install
   ./mvnw spring-boot:run

   # Or using your IDE
   # Run InstagramApplication.java as Java Application
   ```

   Server will start on `http://localhost:5454`

### Frontend Setup

1. **Navigate to client directory**
   ```bash
   cd client-instagram/client
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure Cloudinary** (Optional, for image uploads)
   - Sign up at [Cloudinary](https://cloudinary.com/)
   - Update credentials in `src/Config/UploadToCloudinary.js`

4. **Start development server**
   ```bash
   npm start
   ```

   Application will open at `http://localhost:3000`

---

## 🎯 Usage

### Creating an Account

1. Navigate to `http://localhost:3000/signup`
2. Fill in registration form:
   - Email
   - Full Name
   - Username
   - Password
3. Click "Sign up"
4. Automatically redirected to login

### Logging In

1. Navigate to `http://localhost:3000/login`
2. Enter email and password
3. Click "Sign in"
4. Redirected to home feed

### Creating a Post

1. Click "+" icon or "Create" in sidebar
2. Select image/video to upload
3. Add caption and location (optional)
4. Click "Share" to publish

### Viewing Stories

1. Click on user's story circle at top of home page
2. Stories auto-advance with progress bar
3. Tap left/right to navigate between stories
4. Click "X" to exit story viewer

### Following Users

1. Search for users using search bar
2. Click on user profile
3. Click "Follow" button
4. User's posts will appear in your feed

---

## 🔒 Security Features

### Implemented Security Measures

1. **Password Encryption**: Passwords hashed using BCrypt
2. **JWT Authentication**: Stateless token-based authentication
3. **CORS Configuration**: Controlled cross-origin requests
4. **SQL Injection Prevention**: JPA parameterized queries
5. **XSS Protection**: Input validation and sanitization
6. **Authorization**: Role-based access control
7. **Secure Headers**: Spring Security default headers

### JWT Token Structure
```json
{
  "sub": "user@example.com",
  "iat": 1234567890,
  "exp": 1234654290
}
```

**Token Expiration**: 24 hours (configurable)

---

## 📱 Responsive Design

The application is fully responsive with breakpoints for:
- **Mobile**: < 640px
- **Tablet**: 640px - 1024px
- **Desktop**: > 1024px

**Mobile Optimizations**:
- Collapsible sidebar
- Touch-friendly interactions
- Optimized image loading
- Swipe gestures for stories

---

## 🐛 Known Issues & Limitations

1. **Real-time Notifications**: Not implemented (requires WebSocket)
2. **Direct Messaging**: Not implemented
3. **Video Posts**: Limited video format support
4. **Story Expiration**: Manual cleanup required (no scheduled tasks)
5. **Image Optimization**: Large images may slow performance
6. **Mobile App**: No native mobile app (web only)

---

## 🔮 Future Enhancements

### Planned Features

**High Priority**
- [ ] Real-time chat/messaging
- [ ] Push notifications
- [ ] Email verification
- [ ] Password reset functionality
- [ ] Two-factor authentication

**Medium Priority**
- [ ] Dark mode
- [ ] Video posts in feed
- [ ] Multiple image posts (carousel)
- [ ] Hashtag support
- [ ] Mentions in comments
- [ ] Post sharing
- [ ] Story highlights

**Low Priority**
- [ ] Advanced search filters
- [ ] User verification badges
- [ ] Post analytics
- [ ] Explore page algorithm
- [ ] Live streaming
- [ ] IGTV functionality

---

## 🛠 Development

### Running Tests

**Backend Tests**
```bash
cd instagram-server/instagram
./mvnw test
```

**Frontend Tests**
```bash
cd client-instagram/client
npm test
```

### Building for Production

**Backend**
```bash
./mvnw clean package
# JAR file created in target/ directory
java -jar target/instagram-0.0.1-SNAPSHOT.jar
```

**Frontend**
```bash
npm run build
# Build files created in build/ directory
# Deploy to any static hosting service
```

---

## 📝 API Testing

You can test the API using tools like **Postman** or **cURL**.

**Example: Register User**
```bash
curl -X POST http://localhost:5454/signup \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "password123",
    "username": "johndoe",
    "name": "John Doe"
  }'
```

**Example: Get Posts (Authenticated)**
```bash
curl -X GET http://localhost:5454/api/posts/all \
  -H "Authorization: Bearer <your-jwt-token>"
```

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

## 🙏 Acknowledgments

- **Spring Boot** team for the excellent framework
- **React** community for comprehensive documentation
- **Cloudinary** for image/video hosting
- **JWT** for secure authentication
- Instagram for the design inspiration

---

## 📞 Support

For issues, questions, or contributions:
- Open an issue on GitHub
- Submit a pull request
- Contact the maintainers

---

<div align="center">

**Built with ❤️ using Java Spring Boot and React**

</div>
