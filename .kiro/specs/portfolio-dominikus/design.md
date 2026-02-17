# Design Document - Portfolio Website

## Overview

Portfolio website modern yang menampilkan keahlian teknik informatika melalui showcase proyek kerja praktek. Website akan dibangun sebagai Single Page Application (SPA) dengan fokus pada user experience yang optimal dan responsive design. Sistem akan menampilkan kompetensi teknis, implementasi proyek nyata, dan pencapaian akademik dengan pendekatan yang profesional dan interaktif.

## Architecture

### System Architecture
- **Frontend**: React.js dengan TypeScript untuk type safety
- **Styling**: Tailwind CSS untuk rapid development dan consistent design
- **State Management**: React Context API untuk global state
- **Routing**: React Router untuk navigation
- **Build Tool**: Vite untuk fast development dan optimized builds
- **Deployment**: Static hosting (Netlify/Vercel)

### Component Architecture
```
src/
├── components/
│   ├── common/           # Reusable UI components
│   ├── sections/         # Page sections (Hero, About, Projects, etc.)
│   └── layout/           # Layout components (Header, Footer, Navigation)
├── pages/                # Main page components
├── hooks/                # Custom React hooks
├── utils/                # Utility functions
├── types/                # TypeScript type definitions
└── assets/               # Static assets (images, icons)
```

## Components and Interfaces

### Core Components

#### 1. Navigation Component
```typescript
interface NavigationProps {
  activeSection: string;
  onSectionChange: (section: string) => void;
}
```

#### 2. Hero Section
```typescript
interface HeroSectionProps {
  name: string;
  title: string;
  institution: string;
  description: string;
  profileImage: string;
}
```

#### 3. Technical Skills Component
```typescript
interface TechnicalSkill {
  category: string;
  skills: string[];
  proficiencyLevel: 'beginner' | 'intermediate' | 'advanced';
}

interface TechnicalSkillsProps {
  skills: TechnicalSkill[];
}
```

#### 4. Project Showcase Component
```typescript
interface Project {
  id: string;
  title: string;
  description: string;
  technologies: string[];
  features: string[];
  demoUrl?: string;
  codeUrl?: string;
  images: string[];
  metrics?: ProjectMetrics;
}

interface ProjectMetrics {
  performanceImprovement?: string;
  accuracyRate?: string;
  processingTime?: string;
}
```

#### 5. Contact Form Component
```typescript
interface ContactFormData {
  name: string;
  email: string;
  subject: string;
  message: string;
}

interface ContactFormProps {
  onSubmit: (data: ContactFormData) => Promise<void>;
}
```

## Data Models

### Portfolio Data Structure
```typescript
interface PortfolioData {
  personal: PersonalInfo;
  education: EducationInfo;
  projects: Project[];
  skills: TechnicalSkill[];
  contact: ContactInfo;
  supervisors: SupervisorInfo[];
}

interface PersonalInfo {
  name: string;
  studentId: string;
  program: string;
  institution: string;
  profileImage: string;
  bio: string;
}

interface EducationInfo {
  program: string;
  institution: string;
  department: string;
  graduationDate: string;
  gpa?: string;
}

interface SupervisorInfo {
  name: string;
  nip: string;
  role: 'pembimbing' | 'penguji' | 'koordinator';
}

interface ContactInfo {
  email: string;
  phone?: string;
  linkedin?: string;
  github?: string;
  location: string;
}
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system-essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

Property 1: Technical skills display completeness
*For any* technical skills data, the rendered skills section should display all skill categories and their associated items
**Validates: Requirements 1.2**

Property 2: Project details rendering
*For any* project data, the project showcase should display architecture, technologies, and implementation details
**Validates: Requirements 2.1, 2.3**

Property 3: Metrics and results display
*For any* project with metrics data, the results section should display all performance improvements and benchmarks
**Validates: Requirements 2.4, 3.5**

Property 4: OCR project technical details
*For any* OCR project data, the system should display algorithms, libraries, and architectural information
**Validates: Requirements 3.1, 3.3**

Property 5: Responsive layout adaptation
*For any* screen size, the layout should adapt appropriately while maintaining content readability and navigation accessibility
**Validates: Requirements 5.1, 5.2, 5.3, 5.4, 5.5**

Property 6: Form validation consistency
*For any* contact form input, the validation should correctly identify valid emails and required fields
**Validates: Requirements 6.2**

## Error Handling

### Client-Side Error Handling
- **Form Validation**: Real-time validation with user-friendly error messages
- **Image Loading**: Fallback images and loading states for project screenshots
- **Navigation Errors**: Graceful handling of invalid routes
- **Responsive Breakpoints**: Fallback layouts for unsupported screen sizes

### Data Loading States
- **Loading Indicators**: Skeleton screens during data fetching
- **Error Boundaries**: React error boundaries to catch component errors
- **Retry Mechanisms**: Automatic retry for failed network requests
- **Offline Support**: Basic offline functionality with service workers

## Testing Strategy

### Unit Testing Approach
- **Component Testing**: Test individual React components in isolation
- **Utility Function Testing**: Test helper functions and data transformations
- **Hook Testing**: Test custom React hooks behavior
- **Form Validation Testing**: Test form validation logic with various inputs

### Property-Based Testing Approach
- **Library**: fast-check for JavaScript/TypeScript property-based testing
- **Test Configuration**: Minimum 100 iterations per property test
- **Data Generation**: Smart generators for portfolio data, form inputs, and responsive breakpoints
- **Property Validation**: Each correctness property implemented as a single property-based test

### Integration Testing
- **Component Integration**: Test component interactions and data flow
- **Responsive Design Testing**: Test layout behavior across different viewport sizes
- **Form Submission Flow**: Test complete contact form workflow
- **Navigation Testing**: Test routing and section navigation functionality

### Testing Requirements
- Each property-based test must run a minimum of 100 iterations
- Each property-based test must be tagged with: **Feature: portfolio-dominikus, Property {number}: {property_text}**
- Property-based tests must implement exactly one correctness property each
- Unit tests and property tests are complementary and both must be included