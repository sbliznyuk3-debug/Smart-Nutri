# Overview

The "Smart Nutritionist" (or "Pocket Dietitian") is a mobile-first React web application designed to help users manage their dietary needs and nutrition goals. It provides a comprehensive profile management system, personalized nutrition tracking, and AI-powered dietary assistance. The application aims to offer an intuitive interface for tracking food intake, managing dietary restrictions, and receiving personalized nutrition recommendations.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **Framework**: React with TypeScript (Vite build tool)
- **Routing**: Wouter for client-side routing
- **UI Components**: Radix UI primitives with shadcn/ui
- **Styling**: Tailwind CSS with CSS variables
- **State Management**: React Context API for global state, TanStack Query for server state
- **Forms**: React Hook Form with Zod validation
- **Responsive Design**: Mobile-first approach

## Backend Architecture
- **Runtime**: Node.js with Express.js
- **Language**: TypeScript (ES modules)
- **API Design**: RESTful API
- **Error Handling**: Centralized middleware
- **Request Logging**: Custom middleware

## Data Storage Solutions
- **Database**: PostgreSQL with Drizzle ORM
- **Schema**: Shared schema definitions (Drizzle-Zod)
- **Tables**: Profiles, Settings, History
- **Storage Implementation**: In-memory (dev) and PostgreSQL (prod)

## Key Features Architecture
- **Multi-Profile Support**: Users can create and switch dietary profiles.
- **Internationalization**: Multi-language support (8 languages: English, Russian, Ukrainian, Armenian, Spanish, Portuguese, French, Chinese).
- **Voice Input**: Web Speech API integration.
- **Theme System**: Dynamic theming with 10+ pre-defined color schemes.
- **Currency Support**: Multi-currency for pricing features.
- **Shopping Flow**: A 3-step process including Shopping Cart, Store Selection (map-based), and Order Confirmation (modal with share/copy options).
- **AI Orchestrator**: Integrated AI for dietary assistance with multi-language support.
- **Scan Options Dialog**: Modal with three scanning methods - Check calories (/calories), Add by barcode (/product-scan), Add by receipt (/photo-upload). Color-coded UI with blue buttons for calorie/receipt scanning and green for barcode scanning.

## Fridge Management System (December 2024)
- **Automatic Product Addition**: Products automatically added to fridge after scanning (barcode/receipt/photo OCR).
- **Intelligent Ingredient Deduction**: When cooking starts, ingredients are automatically deducted using 15% of current quantity or minimum 0.1 unit.
- **AI-Powered Stock Monitoring**: 
  - OpenAI integration monitors low stock levels
  - Generates purchase recommendations when items reach minimum threshold
  - Creates Russian-language notifications with product suggestions and ordering recommendations
  - Fallback notifications if AI service unavailable
- **Interactive Fridge Cards**: Each product card features:
  - Shopping cart icon: Add to shopping list
  - Pencil icon: Edit quantity, expiry date, and minimum stock level
  - Trash icon: Delete product from fridge
- **Smart Notifications**: Bell icon displays unread count, alerts for expiring and low-stock items
- **Store Website Integration**: 
  - "Go to Store Website" button in OrderReady page with purple gradient styling (ALWAYS VISIBLE)
  - "Go to Store Website" button in StoreCartScreen (shopping list final step) with matching purple gradient
  - "Go to Store Website" button in ShoppingListModal with purple gradient styling (October 2024)
  - All buttons fetch store URLs via /api/stores/find-url endpoint
  - Buttons show loading state, active link, or disabled state based on URL availability
  - Open store websites in new tab for convenient online ordering
  - Fully localized across all 8 supported languages

## Shopping List Modal Enhancement (October 2024)
- **OrderReadyModal Three-Button Layout**: Vertical stack of action buttons
  1. "Copy List" button with pink-to-red gradient
  2. "Share List" button with muted background (opens ShareModal)
  3. "Go to Store Website" button with purple gradient (linear-gradient(135deg, #8b5cf6 0%, #7c3aed 100%))
- **On-Demand Website Search**: 
  - Button searches for store website ONLY when clicked
  - Shows "Поиск сайта..." (Searching for website...) during search
  - Opens store website immediately in new tab when found
  - Shows error toast if website not found
- **Smart Search Logic**: 
  - Uses Google Places API (primary) with placeId if available
  - Falls back to OpenAI GPT-4o-mini for website search if Google fails
  - Handles errors gracefully with user-friendly notifications
- **ShareModal Integration**: Share shopping list via Telegram, WhatsApp, Email, or SMS
- **Localized UI**: All buttons, loading states, and error messages fully translated across 8 languages (EN, RU, UK, HY, ES, PT, FR, ZH)

# External Dependencies

- **Database Provider**: Neon Database (@neondatabase/serverless)
- **AI Services**: OpenAI GPT-4o-mini for stock analysis and recommendations
- **UI Framework**: Radix UI
- **Validation**: Zod
- **Date Handling**: date-fns
- **Build Tools**: ESBuild (server), Vite (client)
- **Session Management**: connect-pg-simple

# Recent Updates (December 2024)

## Product Reservation System & UI Redesign (October 15, 2024)
- **Database Schema Enhancement**:
  - Added `reserved` field to fridgeItems table for tracking reserved quantities
  - Created `reserved_ingredients` table for linking recipes with reserved products
  - Supports recipe preparation workflow with ingredient reservation
- **MyFridgeScreen (My Products) Redesign**:
  - New header: "My Products" with subtitle "Product inventory"
  - Two action buttons: Add (blue) and Scan (green)
  - Add button navigates to /manual-input for text/voice product entry
  - Scan button navigates to /product-scan for barcode scanning
  - Product cards show Available quantity (total - reserved) and In Reserve quantity separately
  - White card background with clean minimalist design
  - Available quantity displayed with gray bullet point
  - In Reserve quantity shown with purple lock icon (only when reserved > 0)
  - Expiry date displayed with red calendar icon
  - Total products counter at the top
- **MainDashboard Enhancement**:
  - Added "My Products" button below profile section
  - Direct navigation to /my-fridge (product inventory)
  - Refrigerator icon for visual consistency
  - Same styling as profile button for UI coherence
- **Translations**: Added 9 new keys (available_quantity, in_reserve, reserve_ingredients, cancel_reserve, scan, add_product, my_products, total_products, product_inventory) across all 8 languages

## Store Website On-Demand Search (October 15, 2024)
- **OrderReadyModal Enhancement**: Changed button behavior from automatic website search to on-demand search
  - Button now searches for store website ONLY when clicked (not on component mount)
  - Shows "Поиск сайта..." during search, opens website immediately when found
  - Displays error toast if website not found
- **Full Translations**: Added 6 new translation keys (searching_website, store_website_opened, website_not_found, website_not_found_desc, error_occurred, try_again_later) for all 8 languages
- **Improved UX**: Users now explicitly trigger website search with immediate visual feedback

## Fridge Management & AI Integration (December 2024)
- Implemented automatic ingredient deduction when cooking recipes (uses 15% of quantity)
- Added AI-powered stock analysis with OpenAI integration
- Created automatic low-stock notifications with purchase recommendations
- Built interactive product cards in MyFridgeScreen with edit/delete/add-to-cart actions
- Integrated store website navigation in OrderReady and StoreCartScreen pages
- "Go to Store Website" button with purple gradient (linear-gradient(135deg, #8b5cf6 0%, #7c3aed 100%))
- All notifications and AI responses properly localized across all 8 languages

## Profile Management Enhancements (October 2024)
- **InitialRouter Component**: Smart welcome screen with automatic profile detection
  - Shows logo, food slider, and "Start" button
  - Checks database for existing profiles on load
  - If profiles exist → automatically redirects to ProfilesScreen
  - If no profiles → shows onboarding flow with Start button
- **ProfilesScreen Enhancements**: 
  - Action menu when clicking on profile (three dots):
    - "Go to Main Screen" - activates profile and navigates to dashboard
    - "Edit Profile" - navigates to profile edit screen (/profiles/:id/edit)
  - Language selection dropdown
  - Back button navigation to dashboard
  - Create New Profile button at the top
- **EditProfileScreen**: Full profile editing functionality
  - Loads existing profile data by ID
  - Same form as CreateProfileScreen with pre-filled data
  - Updates profile via PUT API endpoint
  - Supports voice input for name and restrictions
- **Multi-language Support**: Added `go_to_main_screen`, `edit_profile`, and `goto_store_website` translations for all 8 supported languages (EN, RU, UK, HY, ES, PT, FR, ZH)

## Calorie Tracking & Food Management (October 2024)
- **Manual Food Input**: Dialog-based food entry with text and voice input support
  - "Add Food" button in Daily Tracker opens input dialog
  - Text input field with placeholder for product/dish name
  - Voice input button (microphone icon) for hands-free entry
  - Real-time AI analysis via OpenAI GPT-4o-mini for calorie estimation
- **AI-Powered Nutritional Analysis**: 
  - Automatic calorie, protein, carbs, and fat calculation from food names
  - Fallback nutrition data if AI unavailable
  - Integration with historyItems table for persistent storage
- **Food History Display**: 
  - Real-time display of added food items with calories
  - Time-stamped entries showing when food was added
  - Seamless integration with existing Daily Tracker UI
- **API Endpoint**: `/api/food/analyze-text` for text-based food analysis

## User Flow
1. **First-time user**: InitialRouter (logo) → Start button → Profile creation → ProfilesScreen
2. **Returning user**: InitialRouter (logo with spinner) → Auto-redirect to ProfilesScreen → Select profile → Dashboard or Edit profile
3. **Add Food**: Daily Tracker → "Add Food" button → Enter food name (text/voice) → AI analysis → Auto-add to calorie table