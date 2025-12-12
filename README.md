
# jornal

# NigJournal - Nigerian Academic Publishing Platform

## Overview

NigJournal is a modern, affordable academic journal publishing platform designed specifically for Nigerian researchers and institutions. It provides a comprehensive solution for manuscript submission, peer review, editorial management, and publication.

## Features

### 🎓 For Authors
- **Easy Manuscript Submission**: Streamlined submission process with drag-and-drop file uploads
- **Real-time Status Tracking**: Monitor your manuscript's progress through the review process
- **Affordable Publishing**: Significantly lower costs compared to international journals
- **Dashboard Management**: Comprehensive author dashboard for managing all submissions

### 👥 For Reviewers
- **Efficient Review System**: Structured review forms with evaluation criteria
- **Anonymous Reviews**: Double-blind peer review process
- **Deadline Management**: Clear timelines and reminder notifications
- **Review History**: Track all completed and ongoing reviews

### ✏️ For Editors
- **Editorial Dashboard**: Comprehensive manuscript management system
- **Reviewer Assignment**: Easy assignment and management of peer reviewers
- **Decision Making**: Streamlined editorial decision workflow
- **Statistics & Analytics**: Insights into journal performance

### 🔧 For Administrators
- **User Management**: Complete user role management system
- **Journal Setup**: Configure multiple journals with different scopes
- **Payment Processing**: Integration with Nigerian payment systems
- **Analytics Dashboard**: Comprehensive platform statistics

## Technical Architecture

### Backend (Node.js/Express)
- **RESTful API**: Well-structured API endpoints
- **MongoDB Database**: Flexible document storage
- **JWT Authentication**: Secure user authentication
- **File Management**: Support for manuscript file uploads
- **Email Notifications**: Automated workflow notifications
- **Payment Integration**: Ready for Paystack/Flutterwave integration

### Frontend (Next.js/React)
- **Modern UI**: Clean, responsive design with Tailwind CSS
- **Server-Side Rendering**: Fast loading and SEO optimized
- **Mobile Responsive**: Works perfectly on all devices
- **Real-time Updates**: Dynamic status updates
- **File Upload**: Drag-and-drop manuscript submission

## Installation & Setup

### Prerequisites
- Node.js (v18 or higher)
- MongoDB (local or cloud instance)
- Git

### Backend Setup

1. **Navigate to backend directory**
   ```bash
   cd journal-backend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment variables**
   ```bash
   cp .env.example .env
   ```
   
   Update the `.env` file with your configurations:
   ```
   NODE_ENV=development
   PORT=5000
   MONGODB_URI=mongodb://localhost:27017/nigerian-journal
   JWT_SECRET=your-super-secret-jwt-key
   FRONTEND_URL=http://localhost:3000
   ```

4. **Start the backend server**
   ```bash
   npm run dev
   ```

### Frontend Setup

1. **Navigate to frontend directory**
   ```bash
   cd journal-frontend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm run dev
   ```

4. **Access the application**
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:5000

## Database Schema

### Users Collection
- Personal information (name, email, institution)
- Role-based access (author, reviewer, editor, admin)
- Authentication credentials
- Profile details and expertise

### Manuscripts Collection
- Manuscript metadata (title, abstract, keywords)
- Author information
- File attachments
- Review status and history
- Editorial decisions

### Reviews Collection
- Reviewer assignments
- Evaluation criteria and scores
- Review comments and recommendations
- Submission timelines

### Journals Collection
- Journal configuration
- Editorial board information
- Publishing guidelines
- Fee structure

## API Endpoints

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `GET /api/auth/me` - Get current user
- `PUT /api/auth/profile` - Update user profile

### Manuscripts
- `POST /api/manuscripts` - Submit new manuscript
- `GET /api/manuscripts` - Get user's manuscripts
- `GET /api/manuscripts/:id` - Get specific manuscript
- `PUT /api/manuscripts/:id` - Update manuscript
- `POST /api/manuscripts/:id/submit` - Submit for review

### Reviews
- `POST /api/reviews/assign` - Assign reviewers
- `GET /api/reviews/my-assignments` - Get reviewer assignments
- `PUT /api/reviews/:id/submit` - Submit review
- `POST /api/reviews/:id/accept` - Accept review assignment

### Admin
- `GET /api/admin/dashboard` - Admin dashboard statistics
- `GET /api/admin/users` - Manage users
- `PUT /api/admin/users/:id/role` - Update user roles

## User Roles & Permissions

### Author
- Submit manuscripts
- Track submission status
- Respond to reviewer comments
- View publication history

### Reviewer
- Accept/decline review assignments
- Submit detailed reviews
- Access assigned manuscripts
- View review history

### Editor
- Manage manuscript workflow
- Assign reviewers
- Make editorial decisions
- Monitor journal statistics

### Admin
- Full system access
- User management
- System configuration
- Analytics and reporting

## Publishing Workflow

1. **Submission**: Author submits manuscript with required details
2. **Initial Review**: Editor performs initial screening
3. **Peer Review**: Assigned reviewers evaluate the manuscript
4. **Decision**: Editor makes publication decision based on reviews
5. **Revision** (if needed): Author addresses reviewer comments
6. **Final Decision**: Editor makes final acceptance/rejection
7. **Publication**: Accepted manuscripts are prepared for publication
8. **Post-Publication**: Article tracking and citation management

## Payment Integration

The platform is designed to integrate with Nigerian payment processors:

- **Paystack Integration**: For local Nigerian payments
- **Flutterwave**: Alternative payment processing
- **Bank Transfer**: Direct bank payment options
- **Mobile Money**: Support for mobile payment systems

## Deployment Options

### Local Development
- Use the setup instructions above for local testing

### Cloud Deployment
- **Heroku**: Easy deployment with MongoDB Atlas
- **Vercel**: Frontend deployment (Next.js optimized)
- **DigitalOcean**: Full-stack deployment options
- **AWS**: Scalable cloud infrastructure

## Security Features

- **JWT Authentication**: Secure token-based authentication
- **Password Hashing**: bcrypt password encryption
- **Input Validation**: Comprehensive data validation
- **Rate Limiting**: API rate limiting to prevent abuse
- **CORS Configuration**: Proper cross-origin resource sharing
- **File Upload Security**: Secure file handling and validation

## Performance Optimizations

- **Database Indexing**: Optimized MongoDB queries
- **Caching**: Redis caching for frequent queries
- **Image Optimization**: Next.js automatic image optimization
- **Code Splitting**: Dynamic imports for better loading
- **Compression**: Response compression for faster delivery

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support & Contact

For support or questions:
- Email: support@nigjournal.com
- GitHub Issues: Create an issue in this repository
- Documentation: Check the wiki for detailed guides

## Roadmap

### Phase 1 (Current)
- ✅ Basic manuscript submission system
- ✅ User authentication and authorization
- ✅ Peer review workflow
- ✅ Editorial dashboard

### Phase 2 (Next)
- 📋 Payment integration with Nigerian processors
- 📋 Advanced manuscript formatting tools
- 📋 Email notification system
- 📋 Mobile app development

### Phase 3 (Future)
- 📋 Citation tracking and metrics
- 📋 Integration with academic databases
- 📋 Advanced analytics and reporting
- 📋 Multi-language support

---

**Built with ❤️ for Nigerian Academia**

*Making quality academic publishing accessible and affordable for Nigerian researchers and institutions.*
924cacd (jornal project)
# journals
03daaaf3103e66ed49dd32bd487f94cbf0b18cac
