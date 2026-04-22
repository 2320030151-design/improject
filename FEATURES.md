# Food Allergy Alert System - Frontend

A complete React/Next.js frontend for managing food allergies and discovering safe restaurants.

## Features

### 1. **Authentication**
- **Login & Register Pages**: Email/password-based authentication
- **Session Management**: User data persisted via localStorage
- **Demo Mode**: Any email/password combination works for testing

### 2. **Dashboard**
- **Overview**: Stats on allergies, favorite restaurants, and recent alerts
- **Quick Actions**: Fast access to add allergies, search restaurants, and manage settings
- **Recent Alerts**: View latest ingredient changes and menu updates
- **Responsive Design**: Works seamlessly on mobile, tablet, and desktop

### 3. **Allergy Management**
- **Add/Track Allergies**: Create detailed allergen profiles with:
  - Allergen name and category (nuts, shellfish, dairy, eggs, soy, wheat, fish, sesame, other)
  - Severity levels (mild, moderate, severe)
  - Custom notes for symptoms or triggers
  - Automatic date tracking
- **View All Allergies**: List view with color-coded severity badges
- **Remove Allergies**: Delete allergens as needed
- **Safety Tips**: Built-in reminders about cross-contamination

### 4. **Restaurant Search**
- **Browse Restaurants**: 6 pre-seeded restaurant examples with full details
- **Search & Filter**: 
  - Search by name or cuisine type
  - Filter by cuisine category
- **Allergy Compatibility Score**: Automatic calculation showing how safe each restaurant is for your specific allergies
- **Restaurant Details Modal**: Click any restaurant to see:
  - Detailed contact information
  - Allergen-friendly options
  - Rating and review count
  - Favorite/save functionality
- **Real-time Ratings**: Star ratings and review counts

### 5. **Alerts System**
- **Alert Feed**: View all ingredient changes, menu updates, safety recalls, and promotions
- **Critical Alerts Banner**: Prominent warning for high-severity alerts
- **Filter & Sort**: 
  - Filter by alert type (ingredient changes, menu updates, recalls, promotions)
  - Filter by status (unread, read, all)
- **Alert Statistics**: See total, unread, and critical alert counts
- **Mark as Read**: Individual or bulk marking of alerts
- **Color-Coded Severity**: Visual indicators for info, warning, and critical alerts

### 6. **Settings & Profile**
- **Profile Information**: View account details
- **Notification Preferences**:
  - Email notifications
  - Push notifications (future feature)
- **Alert Customization**:
  - Ingredient change alerts
  - Menu update alerts
  - Reminder alerts
  - Restricted allergen alerts
- **Privacy & Security**:
  - Privacy mode toggle
  - Change password (UI placeholder)
  - Manage active sessions

## User Flow

1. **First Time**: User visits the app → Redirected to login
2. **Sign Up/Login**: Create account or sign in with any credentials
3. **Add Allergies**: Start by adding their specific allergies
4. **Search Restaurants**: Browse restaurants with compatibility scores
5. **Set Preferences**: Customize notification and alert settings
6. **Stay Updated**: Receive and manage alerts about ingredient/menu changes

## Technical Architecture

### State Management
- **AuthContext**: Manages user authentication and profile data
- **AllergyContext**: Manages user allergies and cross-component state
- **localStorage**: Persistent client-side data storage for demo purposes

### Components
- Built with shadcn/ui components for consistency
- Lucide React icons for all UI elements
- Tailwind CSS for styling
- Fully responsive with mobile-first design

### Color Scheme
- **Primary (Blue)**: #0099FF - Main actions and highlights
- **Secondary (Green)**: #22C55E - Success and positive states
- **Destructive (Red)**: #EF4444 - Warnings and danger actions
- **Neutral Grays**: Background and text colors

## Demo Data

Pre-seeded with:
- **6 Sample Restaurants** with various cuisines and allergen info
- **Sample Alerts** showing different severity levels and types
- **Mock Allergen Data** for demonstration

## Getting Started

### Installation
```bash
npm install
# or
pnpm install
```

### Running Locally
```bash
npm run dev
# or
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Demo Credentials
- Any email address
- Any password (minimum 6 characters)

## Backend Integration

This frontend is ready to connect to a Spring Boot or Node.js backend. Key endpoints to implement:

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `POST /api/auth/logout` - User logout

### Allergies
- `GET /api/allergies` - Get user's allergies
- `POST /api/allergies` - Add new allergy
- `DELETE /api/allergies/{id}` - Remove allergy
- `PUT /api/allergies/{id}` - Update allergy

### Restaurants
- `GET /api/restaurants` - Get all restaurants
- `GET /api/restaurants/{id}` - Get restaurant details
- `GET /api/restaurants/search?q=query` - Search restaurants
- `POST /api/restaurants/{id}/favorite` - Save favorite

### Alerts
- `GET /api/alerts` - Get user's alerts
- `PUT /api/alerts/{id}/read` - Mark as read
- `DELETE /api/alerts/{id}` - Delete alert

## Future Enhancements

1. **Backend Integration**: Replace localStorage with real API calls
2. **Push Notifications**: Browser and mobile push notifications
3. **Social Features**: Share allergy profiles, restaurant reviews
4. **Advanced Analytics**: Charts and trends of allergen exposure
5. **Community**: User ratings and reviews of restaurants
6. **Mobile App**: Native mobile app with offline support
7. **OCR**: Scan restaurant menus with camera
8. **Real Data**: Integration with actual restaurant APIs

## Styling & Customization

The app uses a modern, clean aesthetic suitable for health/wellness applications:
- **Typography**: Geist font family (system font stack)
- **Spacing**: Consistent 4px base unit via Tailwind
- **Borders**: Soft rounded corners (0.625rem default)
- **Dark Mode**: Full dark mode support with CSS variables

## Accessibility

- Semantic HTML elements
- ARIA labels and roles where needed
- Keyboard navigation support
- Screen reader friendly
- Color contrast compliance (WCAG 2.1 AA)

## License

This project is part of the Food Allergy Alert System demo.
