# crypto-fantasy-league — Design System & Screen Specifications

> This is the ONLY design reference. Build exactly what is described here.
> Colors, typography, spacing, layouts, copy, and animations are all specified — do not guess.

## 1. Design Philosophy
- **Emotional Tone**: Playful and engaging, yet professional. The platform should evoke excitement and curiosity, akin to the thrill of fantasy sports but with the sophistication of financial markets.
- **Reference Products**: "Feels like Robinhood meets Discord." The interface should be sleek and intuitive like Robinhood, with community and social interaction features reminiscent of Discord.
- **User Feeling**: Users should feel empowered and excited, experiencing a sense of achievement and competition as they manage their crypto portfolios and climb the leaderboards.

## 2. Design Tokens

### Colors
```javascript
const colors = {
  primary: {
    50: '#EFF6FF',
    100: '#DBEAFE',
    200: '#BFDBFE',
    300: '#93C5FD',
    400: '#60A5FA',
    500: '#3B82F6',
    600: '#2563EB',
    700: '#1D4ED8',
    800: '#1E40AF',
    900: '#1E3A8A',
    950: '#172554',
  },
  secondary: {
    50: '#FDF2F8',
    100: '#FCE7F3',
    200: '#FBCFE8',
    300: '#F9A8D4',
    400: '#F472B6',
    500: '#EC4899',
    600: '#DB2777',
    700: '#BE185D',
    800: '#9D174D',
    900: '#831843',
    950: '#6B123A',
  },
  accent: {
    50: '#FFF7ED',
    100: '#FFEDD5',
    200: '#FED7AA',
    300: '#FDBA74',
    400: '#FB923C',
    500: '#F97316',
    600: '#EA580C',
    700: '#C2410C',
    800: '#9A3412',
    900: '#7C2D12',
    950: '#651C0B',
  },
  neutral: {
    50: '#F9FAFB',
    100: '#F3F4F6',
    200: '#E5E7EB',
    300: '#D1D5DB',
    400: '#9CA3AF',
    500: '#6B7280',
    600: '#4B5563',
    700: '#374151',
    800: '#1F2937',
    900: '#111827',
    950: '#0A0F1C',
  },
  success: '#10B981',
  warning: '#FBBF24',
  error: '#EF4444',
  info: '#3B82F6',
};
```

### Typography
```css
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;700&display=swap');

body {
  font-family: 'Inter', sans-serif;
}

h1 {
  font-size: 2.25rem; /* 36px */
  line-height: 2.5rem;
  font-weight: 700;
}

h2 {
  font-size: 1.875rem; /* 30px */
  line-height: 2.25rem;
  font-weight: 700;
}

h3 {
  font-size: 1.5rem; /* 24px */
  line-height: 2rem;
  font-weight: 700;
}

body, p {
  font-size: 1rem; /* 16px */
  line-height: 1.5rem;
  font-weight: 400;
}

caption {
  font-size: 0.875rem; /* 14px */
  line-height: 1.25rem;
  font-weight: 500;
}
```

### Spacing
- Base unit: 8px
- Scale: 4, 8, 12, 16, 24, 32, 48, 64, 96

### Border Radius
- sm: 4px
- md: 8px
- lg: 12px
- xl: 16px
- full: 9999px

### Shadows
```css
.shadow-sm {
  box-shadow: 0 1px 2px 0 rgba(0, 0, 0, 0.05);
}

.shadow-md {
  box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06);
}

.shadow-lg {
  box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
}

.shadow-xl {
  box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04);
}
```

### Animations
```css
.fade-in {
  animation: fadeIn 300ms ease-in-out;
}

.slide-up {
  animation: slideUp 300ms ease-out forwards;
}

.scale-in {
  animation: scaleIn 200ms ease-in-out;
}

.card-hover {
  transition: box-shadow 200ms ease, transform 200ms ease;
}

.list-stagger {
  animation: listStagger 200ms ease-in-out;
}

.number-count {
  animation: numberCount 500ms ease-in-out;
}

.skeleton-pulse {
  animation: skeletonPulse 1.5s infinite ease-in-out;
}
```

## 3. Layout Patterns

- **Page Shell**: Header height: 64px, Sidebar width: 240px, Content max-width: 1200px, Padding: 16px
- **Grid System**: 12 columns, Gap: 16px, Breakpoints: sm (640px), md (768px), lg (1024px), xl (1280px)
- **Container Max-widths**: sm: 640px, md: 768px, lg: 1024px, xl: 1200px
- **Mobile/Tablet/Desktop Changes**: Sidebar collapses into a bottom navigation bar on mobile, grid columns reduce, header becomes sticky.

## 4. Screen-by-Screen Specification

### Screen: Landing Page — Route: /

**Layout:** Hero section with large headline and CTA, feature highlights in a grid, testimonials below, footer at the bottom.

**Visual Hierarchy:** Hero image and headline → Feature highlights → CTA button.

**Components on this screen:**
- HeroSection — Displays main headline and call-to-action.
- FeatureGrid — Highlights key features in a 3-column layout.
- TestimonialCarousel — Rotating user testimonials.
- Footer — Contains links and contact information.

**Data:** Static content, no API calls.

**Interactive elements:**
- Sign-up button — "Get Started", redirects to /signup.
- Feature tabs — Hover: underline, Active: bold.

**States:**
- **Loading:** Skeleton loaders for images and text blocks.
- **Empty:** N/A
- **Error:** "Unable to load content. Please refresh."

**Mobile differences:** Collapsible menu replaces header links, feature grid becomes a single column.

**Microcopy:** 
- Hero: "Join the Crypto Fantasy League Today!"
- CTA: "Get Started"
- Features: "Track your portfolio", "Compete with friends", "Learn and grow"

### Screen: Sign Up / Sign In — Route: /auth

**Layout:** Centered form with an Auth0 login button and instructions for using Auth0.

**Visual Hierarchy:** "Authenticate with Auth0" button → Instructions for using Auth0.

**Components on this screen:**
- Auth0Button — Initiates authentication via Auth0.
- Instructions — Guides users on how to authenticate using Auth0.

**Data:** None, authentication handled by Auth0.

**Interactive elements:**
- Auth0 login button — "Authenticate with Auth0", triggers Auth0 authentication process.

**States:**
- **Loading:** Spinner next to Auth0 button.
- **Empty:** "Use the button above to authenticate."
- **Error:** "Authentication failed. Please try again."

**Mobile differences:** Button fills screen width, padding increases for touch targets.

**Microcopy:** 
- Form heading: "Welcome Back!"
- Auth0 button: "Authenticate with Auth0"
- Instructions: "Click the button above to securely sign in using Auth0."

### Screen: Dashboard / Home — Route: /dashboard

**Layout:** Sidebar navigation, main content with portfolio overview, leaderboard section on the side.

**Visual Hierarchy:** Portfolio overview → Leaderboard → Recent activity.

**Components on this screen:**
- PortfolioOverview — Displays user's current portfolios.
- LeaderboardSection — Shows top users.
- RecentActivityFeed — Lists recent actions and updates.

**Data:** User portfolio data, crypto market data from CoinGecko.

**Interactive elements:**
- Navigation links — Redirect to respective sections.
- Portfolio cards — Click to view details.

**States:**
- **Loading:** Skeleton loaders for portfolio cards and leaderboard.
- **Empty:** "No portfolios yet. Create one to start tracking."
- **Error:** "Failed to load data. Retry."

**Mobile differences:** Sidebar collapses to a bottom navigation bar, content stacks vertically.

**Microcopy:** 
- Dashboard heading: "Your Dashboard"
- Portfolio CTA: "Create Portfolio"
- Leaderboard heading: "Top Players"

### Screen: Core Entity List (Portfolios) — Route: /portfolios

**Layout:** List of portfolios with performance summaries, action buttons for each.

**Visual Hierarchy:** Portfolio name → Performance graph → Action buttons.

**Components on this screen:**
- PortfolioCard — Displays summary of each portfolio.
- ActionButton — Allows quick actions like edit or delete.

**Data:** User's portfolio list from internal API.

**Interactive elements:**
- Portfolio cards — Click to view detailed portfolio.
- Action buttons — "Edit", "Delete", triggers respective actions.

**States:**
- **Loading:** Placeholder cards with shimmering effect.
- **Empty:** "No portfolios found. Create your first portfolio."
- **Error:** "Unable to fetch portfolios. Retry."

**Mobile differences:** Single-column list, action buttons become icons.

**Microcopy:** 
- Page heading: "Your Portfolios"
- Empty state: "Create your first portfolio to start tracking."

### Screen: Core Entity Detail (Portfolio Detail) — Route: /portfolio/:id

**Layout:** Detailed view with performance chart, crypto allocation, historical data.

**Visual Hierarchy:** Performance chart → Crypto allocation → Historical data.

**Components on this screen:**
- PerformanceChart — Visualizes portfolio performance over time.
- CryptoAllocation — Shows distribution of assets.
- HistoricalDataTable — Lists past performance metrics.

**Data:** Portfolio details and performance data from CoinGecko.

**Interactive elements:**
- Tabs — Switch between different data views.
- Edit button — "Edit Portfolio", opens edit form.

**States:**
- **Loading:** Chart skeleton with loading spinner.
- **Empty:** "No data available. Check back later."
- **Error:** "Error loading portfolio details. Retry."

**Mobile differences:** Stacked sections, tabs become dropdowns.

**Microcopy:** 
- Page heading: "Portfolio Details"
- Edit button: "Edit Portfolio"
- Empty state: "No data available."

### Screen: User Profile / Settings — Route: /profile

**Layout:** Profile info at the top, settings options below.

**Visual Hierarchy:** Profile picture and name → Settings options.

**Components on this screen:**
- ProfileInfo — Displays user's personal information.
- SettingsOptions — Allows configuration of account settings.
- NotificationPreferences — Manage email and push notifications.

**Data:** User profile data from internal API.

**Interactive elements:**
- Edit buttons — "Edit", opens respective edit forms.
- Toggle switches — Enable/disable settings.

**States:**
- **Loading:** Placeholder for profile picture and text.
- **Empty:** "Complete your profile to enhance your experience."
- **Error:** "Failed to load profile. Retry."

**Mobile differences:** Settings in accordion format, profile info expands.

**Microcopy:** 
- Profile heading: "Your Profile"
- Edit button: "Edit"
- Notification toggle: "Enable Notifications"

## 5. Component Specifications

### PortfolioCard
- **Purpose**: Displays a summary of a user's portfolio.
- **Visual Description**: Card with a shadow, primary color border, includes portfolio name, total value, and performance percentage.
- **Props**: 
  ```typescript
  interface PortfolioCardProps {
    id: string;
    name: string;
    totalValue: number;
    performance: number;
  }
  ```
- **States**: 
  - **Default**: Normal view.
  - **Hover**: Shadow increases, slight scale up.
  - **Active**: Shadow persists, border color darkens.
  - **Loading**: Shows skeleton.
  - **Error**: Displays error message.
- **Animation**: Card hover — 200ms ease, transform scale(1.05).
- **Responsive**: Stacks vertically on smaller screens.

### CryptoSelector
- **Purpose**: Allows users to select cryptocurrencies for their portfolio.
- **Visual Description**: Grid of crypto cards, each with a checkbox, name, and current price.
- **Props**: 
  ```typescript
  interface CryptoSelectorProps {
    availableCryptos: Crypto[];
    selectedCryptos: string[];
    onSelect: (cryptoId: string) => void;
    onDeselect: (cryptoId: string) => void;
  }
  ```
- **States**: 
  - **Default**: Normal grid view.
  - **Selected**: Card background changes to primary color.
  - **Hover**: Border color intensifies.
- **Animation**: Card selection — 150ms ease-in, background color change.
- **Responsive**: Adjusts grid layout based on screen size.

### LeaderboardTable
- **Purpose**: Displays the leaderboard with user rankings.
- **Visual Description**: Table with alternating row colors, rank, user name, and score.
- **Props**: 
  ```typescript
  interface LeaderboardTableProps {
    entries: LeaderboardEntry[];
    onFilterChange: (filter: LeaderboardFilter) => void;
  }
  ```
- **States**: 
  - **Default**: Normal table view.
  - **Hover**: Row background lightens.
  - **Loading**: Shows skeleton rows.
  - **Error**: Displays error message.
- **Animation**: Row hover — 200ms ease, background color change.
- **Responsive**: Collapses columns on smaller screens.

## 6. Micro-interactions & Delight

- **Success Celebrations**: Confetti animation and haptic feedback on mobile when a portfolio is successfully created.
- **Error Feedback**: Inline error messages with a shake animation for forms.
- **Page Transitions**: Fade-in effect for page loads (300ms ease-in-out).
- **List Loading**: Staggered fade-in for leaderboard entries (100ms delay between items).
- **Pull-to-Refresh**: Available on mobile for portfolio lists.
- **Optimistic Updates**: Immediate UI update on portfolio changes before server confirmation.

## 7. Onboarding Flow

- **Step 1**: Welcome screen with a brief tutorial overlay. "Welcome to Crypto Fantasy League! Let's get started."
- **Step 2**: Guided portfolio creation. "Select your favorite cryptocurrencies to build your first portfolio."
- **Step 3**: Quick tour of the dashboard and leaderboard. "Here's where you track your performance and compete with others."
- **Steps to First Value**: 3 steps to start tracking a portfolio.
- **Skip/Defer**: Option to skip tutorial with a "Learn as you go" toggle.
