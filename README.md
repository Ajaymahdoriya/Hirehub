# HireHub

A modern job portal application built with React, Vite, and Supabase. HireHub connects job seekers with recruiters, offering a seamless experience for posting, searching, and managing job opportunities.

## Features

- 🔐 **Authentication** - Secure user authentication with Clerk
- 💼 **Job Listings** - Browse and search available job opportunities
- 📝 **Post Jobs** - Recruiters can post and manage job listings
- ❤️ **Save Jobs** - Save favorite job listings for later
- 📊 **My Jobs** - Track your posted jobs (recruiters) or applications
- 🎨 **Dark/Light Theme** - Toggle between themes with theme provider
- 📱 **Responsive Design** - Mobile-friendly interface

## Tech Stack

- **Frontend**: React 19, Vite
- **Styling**: Tailwind CSS, shadcn/ui components
- **Authentication**: Clerk
- **Database**: Supabase
- **Routing**: React Router DOM
- **Icons**: Lucide React
- **State Management**: React Hooks
- **Form Handling**: React Hook Form
- **Location Data**: Country State City

## Prerequisites

- Node.js 20.19+ or 22.12+
- npm or yarn
- Supabase account
- Clerk account

## Installation

1. Clone the repository:
```bash
git clone https://github.com/Ajaymahdoriya/Hirehub.git
cd Hirehub
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file in the root directory with the following variables:
```env
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_PUBLISHABLE_DEFAULT_KEY=your_supabase_key
VITE_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
```

4. Start the development server:
```bash
npm run dev
```

## Build for Production

```bash
npm run build
```

## Deployment

This project is optimized for deployment on Vercel:

1. Push your code to GitHub
2. Import the project in Vercel
3. Add environment variables in Vercel dashboard
4. Deploy!

## Project Structure

```
src/
├── api/              # API integration files
├── components/       # Reusable components
│   ├── ui/          # UI components (shadcn)
│   └── ...
├── layouts/         # Layout components
├── pages/           # Page components
├── hooks/           # Custom React hooks
├── lib/             # Utility functions
└── App.jsx          # Main app component
```

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is open source and available under the MIT License.

## Author

Built by Ajay Mahdoriya

---

For more information or support, please open an issue in the GitHub repository.
