# Architecture

## Application Structure

The application follows the Next.js App Router pattern with the following key directories:

- `/src/app`: Core application structure organized by routes
- `/src/app/components`: Reusable React components
- `/src/app/api`: API routes for data fetching
- `/outstatic`: Content management system files

## Component Architecture

The application uses a modular component structure:

### Layout Components
- `Layout.tsx`: Main layout wrapper with Navbar and Footer
- `BodyWrapper.tsx`: Conditional body styling
- `Navbar.tsx`: Navigation component
- `Footer.tsx`: Footer with site links and recent posts

### Page Components
- `page.tsx` in each route directory: Main page components for each route

### UI Components
- `Card.tsx`: Reusable card component for blog posts
- `Button.tsx`: Button and link button components

## Data Flow

1. Blog content is stored as MDX files in the Outstatic CMS (`/outstatic/content/posts`)
2. API routes retrieve and process content (`/api/get-posts`, `/api/fetch`)
3. Page components fetch and render the content
4. Dynamic routes like `/blog/[slug]` render individual blog posts

# User Interface

## Design Principles

The blog follows a clean, modern design with:
- Consistent color scheme using dark blue backgrounds and light shades of text for readability
- Responsive design that adapts to different screen sizes
- Clear typography hierarchy for content organization

## Pages

### Home Page
- Hero section with introduction
- Recent blog posts displayed in card format
- Call-to-action buttons for navigation

### Blog Page
- List of all blog posts sorted by publication date
- Individual cards for each post with title, excerpt, and date
- Navigation back to home page

### Blog Post Page
- Clean article layout with title and publication date
- Formatted content using typography styling
- Consistent with overall site design

### About Page
- Personal introduction with profile image
- Skills categorized into Frontend, Backend, DevOps, and Other
- Connect section with links to GitHub, LinkedIn, and source code

## Navigation

- Persistent navbar at the top of all pages
- Footer with site navigation, latest posts, and contact links