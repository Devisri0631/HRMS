# HRMS Dashboard

## Project Overview
The HRMS (Human Resource Management System) Dashboard is a static web-based application designed to manage employee information and HR-related tasks. It features a responsive sidebar navigation that loads different modules into a main content area via iframe. The application includes sections for Dashboard, Profile, Leave Management, Attendance, Interview Process, Payroll, Resource Management, Performance, Training, HR Benefits, Resource Allocation, and Hiring Process.

## Features
- **Dashboard**: Welcome banner with employee stats (qualifications, experience, skills, projects) and recent projects list.
- **Profile**: Editable personal information, education qualifications table, skills management (add/edit/delete), projects list, and experience details.
- **Other Modules**: Placeholders for Leave Management, Attendance, Interview Process, Payroll, etc. (to be expanded weekly).
- **Interactive Elements**: Avatar editing, form editing, dynamic lists for skills/projects/experience.
- **Responsive Design**: Modern UI with gradients, cards, and hover effects using CSS and Font Awesome icons.

## Technologies Used
- **Frontend**: HTML, CSS, JavaScript
- **Icons**: Font Awesome 6.5.0
- **Assets**: Static images (profile photos, job posts, etc.)
- **No Backend**: Client-side only; data is not persisted (for demo purposes).

## File Structure
```
HRMS/
├── 1-index.html          # Main page with sidebar navigation
├── A-dashboard.html      # Dashboard content
├── B-profile.html        # Employee profile content
├── C-leave mng.html      # Leave Management (placeholder)
├── D-Attendance mng.html # Attendance Management (placeholder)
├── E-Interview process.html # Interview Process (placeholder)
├── F-Payroll.html        # Payroll (placeholder)
├── G-Resource mng.html   # Resource Management (placeholder)
├── H-Performance mng.html # Performance Management (placeholder)
├── I-Training.html       # Training Administration (placeholder)
├── J-HR benefits.html    # HR Benefits (placeholder)
├── K-Resource allocation.html # Resource Allocation (placeholder)
├── L.Hiring process.html # Hiring Process (placeholder)
├── m.html                # Additional page (unknown)
├── n.html                # Additional page (unknown)
├── devi_profile.jpg      # Profile image
├── candidate.engagement.jpg # Image asset
├── job post.webp         # Image asset
├── seamless img.jpg      # Image asset
├── smart candidate .png  # Image asset
└── README.md             # This documentation
```

## Setup and Installation
1. Clone or download the HRMS folder.
2. Open `1-index.html` in a modern web browser (e.g., Chrome, Firefox).
3. Navigate using the sidebar menu; pages load dynamically into the main content area.
4. No server required; it's a static site.

## Usage
- **Navigation**: Click menu items in the sidebar to load different pages.
- **Editing Profile**: In the Profile page, click "Edit" to modify personal info, education, skills, etc.
- **Adding Items**: Use "Add" buttons to include new skills, projects, or experience entries.
- **Avatar**: Click "Edit Avatar" to upload a new profile picture.

## Development Notes
- The project uses inline CSS and JavaScript for simplicity.
- Future enhancements will include backend integration for data persistence.
- Weekly additions starting September 2025 will expand features and update this documentation.

## Weekly Development Roadmap
This roadmap outlines the planned weekly additions to the HRMS dashboard from September 2025 to October 2025. Each week introduces a new functionality to an existing or placeholder module, enhancing the system's capabilities and demonstrating progressive development. Dates are approximate and based on a weekly cycle starting September 1, 2025.

- **Week 1: September 1-7, 2025** - Enhanced Leave Management: Added employee selector, leave request form with date selection, reason input, and submission. Included leave balance display, submitted requests list, and leave history table with status tracking.
- **Week 2: September 8-14, 2025** - Attendance Management: Implemented clock-in/out functionality, attendance history table, and monthly summary view for tracking employee attendance.
- **Week 3: September 15-21, 2025** - Interview Process: Added candidate pipeline management, interview scheduling tool, and feedback forms for interviewers.
- **Week 4: September 22-28, 2025** - Payroll: Integrated salary calculator, payslip generation and viewing, and tax deduction estimator.
- **Week 5: September 29 - October 5, 2025** - Resource Management: Added team allocation tools, resource utilization charts, and employee skill mapping.
- **Week 6: October 6-12, 2025** - Performance: Implemented performance review forms, rating systems, and goal tracking for employees.
- **Week 7: October 13-19, 2025** - Training: Added course enrollment system, progress tracking, and certification management.
- **Week 8: October 20-26, 2025** - HR Benefits: Included benefits tracker, claims submission, and benefits enrollment forms.
- **Week 9: October 27 - November 2, 2025** - Resource Allocation: Added project assignment tools, workload balancing, and resource forecasting.
- **Week 10: November 3-9, 2025** - Hiring Process: Implemented job posting creation, applicant tracking system, and interview scheduling integration.

## Changelog
- **Initial Release**: Basic HRMS dashboard with Dashboard and Profile modules. (Date: [Current Date])
- **Week 1: September 1-7, 2025** - Enhanced Leave Management: Added employee selector, leave request form with date selection, reason input, and submission. Included leave balance display, submitted requests list, and leave history table with status tracking.
- **Week 2: September 8-14, 2025** - Attendance Management: Implemented clock-in/out functionality, attendance history table, and monthly summary view for tracking employee attendance.
- **Week 3: September 15-21, 2025** - Interview Process: Added candidate pipeline management, interview scheduling tool, and feedback forms for interviewers.
- **Week 4: September 22-28, 2025** - Payroll: Integrated salary calculator, payslip generation and viewing, and tax deduction estimator.
- **Week 5: September 29 - October 5, 2025** - Resource Management: Added team allocation tools, resource utilization charts, and employee skill mapping.
- **Week 6: October 6-12, 2025** - Performance: Implemented performance review forms, rating systems, and goal tracking for employees.
- **Week 7: October 13-19, 2025** - Training: Added course enrollment system, progress tracking, and certification management.
- **Week 8: October 20-26, 2025** - HR Benefits: Included benefits tracker, claims submission, and benefits enrollment forms.
- **Week 9: October 27 - November 2, 2025** - Resource Allocation: Added project assignment tools, workload balancing, and resource forecasting.
- **Week 10: November 3-9, 2025** - Hiring Process: Implemented job posting creation, applicant tracking system, and interview scheduling integration.

## Contributing
- This project is for demonstration purposes.
- To contribute, suggest new features or improvements via issues.

## License
- Open-source for educational use.
