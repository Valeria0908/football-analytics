This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.



## UI Theme & Component Library

The project includes a dedicated UI Kit designed to establish a consistent visual language and provide reusable interface components for a football analytics platform.

The main goal was to create a unified design system based on the project's visual direction, ensuring consistency across all application pages and providing a foundation for future website and admin panel development.

### 1. Color Theme

A dark sports analytics theme was developed to create a modern, professional interface with good readability and clear visual hierarchy.

The color palette includes:

- **Background:** `#080E16` — main application background.
- **Surface:** `#0E1722` — secondary surfaces and interface areas.
- **Panel:** `#142131` — cards and content panels.
- **Primary:** `#9BE33D` — main accent color used for interactive elements and highlights.
- **Foreground:** `#F3F6F9` — primary text color.
- **Muted:** `#91A0B2` — secondary text and less prominent information.
- **Border:** `#29394A` — borders and separators.
- **Success:** `#36C978` — successful states and positive indicators.
- **Warning:** `#F5B942` — warnings and upcoming match indicators.
- **Danger:** `#EF5350` — errors and negative states.

The color variables are defined centrally in `app/globals.css` and reused throughout the application.

### 2. Typography and Design Rules

The interface uses a consistent typography and spacing approach to maintain readability and visual balance.

The design system includes:

- Consistent font styling and text hierarchy.
- Different text sizes for headings, descriptions, labels and data.
- Unified spacing between interface elements.
- Rounded corners for cards, buttons and input fields.
- Consistent borders and background surfaces.
- Hover, active, disabled, loading and error states where applicable.

### 3. UI Library and Technologies

The project uses a combination of React-based tools and reusable UI components:

- **Next.js** — application framework.
- **React** — component-based interface development.
- **TypeScript** — type safety and maintainability.
- **Tailwind CSS** — styling and responsive layouts.
- **shadcn/ui with Base UI** — foundation for reusable interface components.
- **Lucide React** — icons.
- **Recharts** — data visualization and charts.

The selected tools provide a consistent foundation for building and extending the interface.

### 4. Reusable UI Components

A collection of reusable components was created to support consistent interface development.

**Buttons and Icons**
- Primary and secondary buttons.
- Icon buttons for actions such as adding, editing and deleting.
- Interactive button states.

**Forms and Inputs**
- Text input fields.
- Search fields.
- Select controls and filters.
- Input error states.

**Navigation and Controls**
- Tabs.
- Checkboxes.
- Switches.
- Tooltips and interactive controls.

**Cards and Status Indicators**
- Statistics cards.
- Match cards.
- Status badges for Live, Finished and Upcoming matches.

**Tables and Data Presentation**
- League table.
- Match tables.
- Pagination.
- Structured football statistics.

**Feedback Components**
- Modal windows.
- Notifications.
- Loading indicators.
- Empty states.
- Error states.

### 5. UI Kit Page

A dedicated **UI Kit** page was added to the application at `/ui-kit`.

It brings the main interface components together in one place, making it easier to review their appearance, compare variants and reuse them across different pages.

The page includes buttons, form controls, navigation elements, status badges, statistics cards, match cards, a league table, modal windows, notifications, tooltips and loading and empty states.

### 6. Component States and Variants

Where applicable, components demonstrate different interaction states:

- Default — normal appearance.
- Hover — when the pointer is over an element.
- Active — when an element is pressed.
- Disabled — when interaction is unavailable.
- Loading — while an operation is in progress.
- Error — when input validation or another operation fails.

These variants help maintain predictable and consistent user interactions.

### 7. Responsive Design

The interface was checked on both desktop and mobile screen sizes.

Responsive layouts ensure that navigation, cards, tables, filters and other interface elements remain usable on smaller screens.

### 8. Football-Specific Components

In addition to general UI elements, the project includes components designed specifically for football analytics:

- Match cards with team names and scores.
- Match status indicators.
- Team representations.
- League standings.
- Statistics cards.
- Goals and performance charts.

These elements help present football data in a clear and structured way.

### Implementation in the Application

The UI Kit serves as a central reference for the application's visual design and reusable components.

The shared styling is defined in `app/globals.css`, while reusable UI elements are organized in the `components/` directory. The application layout and navigation are maintained separately, and individual pages reuse shared components to keep the interface consistent.

The design system is applied across the main application pages:

- **Overview** — dashboard with statistics, charts, top teams and recent matches.
- **Matches** — match list, status filters and match details.
- **Teams** — team information and overview.
- **Players** — player search, position filters and sorting.
- **Statistics** — football performance metrics, top scorers and assists.
- **UI Kit** — centralized collection of reusable interface components.

### Final Result

The project now includes a unified dark visual theme, a dedicated UI Kit page and a collection of reusable components tailored to a football analytics platform.

This provides a consistent foundation for the existing application and makes it easier to develop additional pages and administrative interfaces in the future.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
