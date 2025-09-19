# 🌿 Code4Nature

A beginner-friendly web application that teaches programming concepts through nature scene creation. Write simple code-like commands and watch beautiful nature scenes come to life!

## 🎯 Project Overview

Code4Nature is designed to introduce programming concepts to beginners in a fun and visual way. Users write simple commands like "tree", "cow", "river" and the app renders corresponding nature objects on a canvas. It combines learning with creativity and gamification.

## ✨ Features

### 🎨 Visual Programming
- **Simple Command System**: Write natural language commands like "tree", "cow", "river"
- **Real-time Rendering**: See your nature scenes come to life instantly
- **Multiple Objects**: Combine multiple objects in one scene (e.g., "tree tree cow")
- **Beautiful Graphics**: Hand-drawn nature objects using p5.js
- **Animations**: Fish swim with smooth oscillations, water ripples

### 📝 Advanced Syntax Support
- **Plain Words**: `tree cow river farmer`
- **Quoted Prints**: `print("tree tree cow")`
- **Function Calls**: `add("elephant")`
- **For Loops**: `for i in range(3): tree`
- **Mixed Patterns**: Combine all syntax types

### 🏆 Gamification
- **Achievement Badges**: Earn badges for different accomplishments
  - 🌱 **Tree Planter**: Plant 3+ trees
  - 💧 **River Saver**: Create river with 2+ fish
  - 🌲 **Forest Guardian**: Have elephant and tree together
- **Real-time Notifications**: Animated badge alerts
- **Progress Tracking**: Persistent badge storage

### 💾 Scene Management
- **Save Scenes**: Save your favorite creations to a local gallery
- **Load Scenes**: Quickly load and modify saved scenes
- **Gallery View**: Browse all your saved scenes with thumbnails
- **Canvas Snapshots**: Real thumbnails for saved scenes
- **Local Storage**: All data saved locally in your browser

### 🎓 Educational Features
- **Beginner-Friendly**: No complex syntax, just natural words
- **Visual Feedback**: Immediate visual results for every command
- **Progressive Learning**: Start simple, build complexity
- **Modular Code**: Well-commented, educational codebase
- **Extensible**: Easy to add new nature objects and features

## 🚀 Getting Started

### Prerequisites
- Node.js (version 14 or higher)
- npm or yarn package manager

### Installation

1. **Clone or download the project**
   ```bash
   git clone <repository-url>
   cd code4nature
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm run dev
   ```

4. **Open your browser**
   - The app will automatically open at `http://localhost:5173`
   - Or manually navigate to the provided URL

### Building for Production

```bash
npm run build
```

The built files will be in the `dist` directory.

### Optional Backend Server

For server-side scene storage (optional):

```bash
# Install dependencies (includes Express)
npm install

# Start backend server
npm run server
# or
node server.js
```

Server runs on `http://localhost:3001` with API endpoints for scene management.

### Testing

Run unit tests with Jest:

```bash
# Install test dependencies
npm install

# Run all tests
npm test

# Run tests in watch mode
npm run test:watch

# Run tests with coverage
npm run test:coverage
```

See `TESTING.md` for detailed testing instructions and manual test cases.

## 🎮 How to Use

### Basic Commands

Type any of these words in the code editor:

| Command | Description | Example |
|---------|-------------|---------|
| `tree` | Draws a beautiful tree | `tree` |
| `cow` | Adds a friendly cow | `cow` |
| `river` | Creates a flowing river | `river` |
| `elephant` | Draws a majestic elephant | `elephant` |
| `deer` | Adds a graceful deer | `deer` |
| `fish` | Creates swimming fish | `fish` |
| `crab` | Draws a cute crab | `crab` |
| `boat` | Adds a boat on water | `boat` |
| `farmer` | Creates a farmer character | `farmer` |
| `hanuman` | Draws Hanuman mountain | `hanuman` |

### Creating Scenes

1. **Single Objects**: Type one command per line
   ```
   tree
   cow
   river
   ```

2. **Multiple Objects**: Repeat commands for multiple instances
   ```
   tree tree tree
   cow cow
   fish fish fish
   ```

3. **Advanced Syntax**: Use programming-like constructs
   ```
   for i in range(5): tree
   print("cow cow")
   add("elephant")
   ```

4. **Mixed Scenes**: Combine different objects and patterns
   ```
   tree
   print("cow cow")
   for i in range(3): add("fish")
   ```

### Saving and Loading

1. **Save Scene**: Click "💾 Save Scene" after creating your scene
2. **Load Scene**: Click "Load" on any scene in the gallery
3. **Delete Scene**: Click "Delete" to remove unwanted scenes

### Keyboard Shortcuts

- `Ctrl+Enter` (or `Cmd+Enter` on Mac): Run your code
- Auto-save: Your code is automatically saved as you type

## 🏗️ Technical Architecture

### Project Structure

```
code4nature/
├── src/
│   ├── main.js          # Main application controller
│   ├── sketch.js         # p5.js sketch and rendering
│   ├── parser.js         # Command parsing logic
│   ├── ui.js            # UI helper functions
│   └── styles.css       # Responsive styling
├── public/
│   └── assets/          # Placeholder images
│       ├── tree.png
│       ├── cow.png
│       ├── river.png
│       ├── farmer.png
│       ├── elephant.png
│       ├── deer.png
│       ├── fish.png
│       ├── crab.png
│       ├── boat.png
│       └── hanuman.png
├── server.js            # Optional Express backend
├── scenes.json          # Server-side scene storage (auto-created)
├── index.html            # Main HTML file
├── package.json          # Dependencies and scripts
├── jest.config.cjs       # Jest testing configuration
├── babel.config.cjs      # Babel configuration for tests
├── generate-placeholders.html # Image generator tool
├── SERVER_README.md      # Backend documentation
├── TESTING.md           # Testing guide and instructions
└── README.md            # This file
```

### Technology Stack

- **Frontend**: Vanilla JavaScript (ES6+ modules)
- **Build Tool**: Vite for fast development and building
- **Graphics**: p5.js for canvas rendering and animations
- **Storage**: localStorage (default) + optional Express backend
- **Backend**: Express.js with CORS for API endpoints
- **Styling**: CSS3 with modern features (Grid, Flexbox, Gradients)

### Key Components

#### 1. Command Parser (`src/parser.js`)
- Parses user input into executable commands
- Supports multiple syntax patterns
- Validates commands and provides helpful error messages
- Handles for-loops, function calls, and quoted strings

#### 2. p5.js Sketch (`src/sketch.js`)
- Renders nature objects using p5.js
- Handles positioning, scaling, and animations
- Provides smooth visual feedback
- Supports image loading with fallback to drawn shapes

#### 3. Main App (`src/main.js`)
- Coordinates all components
- Manages application state
- Handles user interactions
- Implements gamification and scene management

#### 4. UI Helper (`src/ui.js`)
- Creates and manages UI elements
- Handles styling and interactions
- Provides consistent user experience

## 🎨 Adding Assets

### Using Placeholder Images

The app includes a tool to generate placeholder images:

1. **Open the generator**: Open `generate-placeholders.html` in your browser
2. **Download images**: Click "Download All Images" to get PNG files
3. **Replace placeholders**: Copy downloaded files to `public/assets/`
4. **Restart server**: Run `npm run dev` to see changes

### Adding Custom Images

1. **Create images**: Design 64x64 pixel PNG images
2. **Follow naming**: Use exact filenames (tree.png, cow.png, etc.)
3. **Color scheme**: Use the specified colors for consistency
4. **Replace files**: Put images in `public/assets/` directory

### Image Specifications

- **Size**: 64x64 pixels (square format)
- **Format**: PNG with transparency support
- **Style**: Flat design, simple shapes
- **Colors**: Follow the documented color scheme
- **Naming**: Use exact filenames as specified

## 🔧 Extending the Parser

### Adding New Object Types

1. **Update Parser** (`src/parser.js`):
   ```javascript
   const SUPPORTED_OBJECTS = [
       'tree', 'cow', 'river', 'elephant', 'deer', 
       'fish', 'crab', 'boat', 'farmer', 'hanuman',
       'your_new_object'  // Add here
   ];
   ```

2. **Add Renderer Method** (`src/sketch.js`):
   ```javascript
   case 'your_new_object':
       drawYourNewObject();
       break;
   ```

3. **Implement Draw Function**:
   ```javascript
   function drawYourNewObject() {
       // Your drawing code here
       p.fill(255, 0, 0);
       p.ellipse(0, 0, 20, 20);
   }
   ```

4. **Add Image Path** (`src/sketch.js`):
   ```javascript
   const imagePaths = {
       // ... existing paths
       yourNewObject: '/assets/your_new_object.png'
   };
   ```

### Adding New Syntax Patterns

1. **Define Pattern** (`src/parser.js`):
   ```javascript
   const PATTERNS = {
       // ... existing patterns
       yourPattern: /your_regex_pattern/gi
   };
   ```

2. **Add Parsing Logic**:
   ```javascript
   function parseLine(line, lineNumber) {
       // ... existing logic
       
       // Add your pattern check
       const yourMatch = PATTERNS.yourPattern.exec(line);
       if (yourMatch) {
           // Handle your pattern
       }
   }
   ```

## 🏆 Adding New Badges

### Creating Badge Definitions

1. **Add Badge** (`src/main.js`):
   ```javascript
   this.badges = {
       // ... existing badges
       yourNewBadge: { 
           earned: false, 
           name: '🏆 Your Badge', 
           description: 'Your badge description' 
       }
   };
   ```

2. **Add Badge Logic** (`src/main.js`):
   ```javascript
   checkBadges(sceneObjects) {
       // ... existing badge checks
       
       // Check Your New Badge
       if (!this.badges.yourNewBadge.earned && yourCondition) {
           this.badges.yourNewBadge.earned = true;
           this.showBadgeNotification(this.badges.yourNewBadge);
           newBadgesEarned = true;
       }
   }
   ```

3. **Update Badge Display**:
   ```javascript
   updateBadgesDisplay() {
       // Badge display automatically includes new badges
   }
   ```

### Badge Condition Examples

```javascript
// Count-based badges
if (objectCounts.tree >= 5) { /* award badge */ }

// Combination badges
if (objectCounts.river >= 1 && objectCounts.fish >= 3) { /* award badge */ }

// Complex conditions
const hasAnimals = objectCounts.cow + objectCounts.elephant + objectCounts.deer >= 3;
if (hasAnimals && objectCounts.tree >= 2) { /* award badge */ }
```

## 🚀 Deploy

### Recommended Platforms

#### Vercel (Recommended)
1. **Push to GitHub**: Commit and push your code to a GitHub repository
2. **Connect to Vercel**: 
   - Visit [vercel.com](https://vercel.com)
   - Sign in with GitHub
   - Click "New Project"
   - Import your repository
3. **Configure Build**:
   - Build Command: `npm run build`
   - Output Directory: `dist`
   - Install Command: `npm install`
4. **Deploy**: Click "Deploy" - your app will be live in minutes!

#### Netlify
1. **Push to GitHub**: Commit and push your code to a GitHub repository
2. **Connect to Netlify**:
   - Visit [netlify.com](https://netlify.com)
   - Sign in with GitHub
   - Click "New site from Git"
   - Select your repository
3. **Configure Build**:
   - Build Command: `npm run build`
   - Publish Directory: `dist`
4. **Deploy**: Click "Deploy site" - your app will be live!

#### Replit
1. **Create Repl**: Visit [replit.com](https://replit.com) and create a new Repl
2. **Import Code**: Use GitHub import or copy files manually
3. **Install Dependencies**: Run `npm install` in the Repl console
4. **Run**: Click "Run" - your app will be live instantly!

### Deployment Checklist

- ✅ Code pushed to GitHub
- ✅ Build command configured (`npm run build`)
- ✅ Output directory set (`dist`)
- ✅ Environment variables configured (if needed)
- ✅ Custom domain configured (optional)

### Post-Deployment

- **Test**: Verify all features work on the live site
- **Performance**: Check loading times and responsiveness
- **Analytics**: Add analytics tracking if desired
- **Updates**: Push changes to automatically redeploy

## 🐛 Troubleshooting

### Common Issues

1. **Canvas not showing**
   - Check browser console for errors
   - Ensure p5.js is loaded correctly
   - Try refreshing the page

2. **Commands not working**
   - Check spelling of commands
   - Ensure commands are on separate lines
   - Check browser console for error messages

3. **Scenes not saving**
   - Check if localStorage is enabled
   - Clear browser cache and try again
   - Check browser console for errors

4. **Performance issues**
   - Limit number of objects in scenes
   - Close other browser tabs
   - Try a different browser

### Browser Compatibility

- **Chrome**: Full support
- **Firefox**: Full support
- **Safari**: Full support
- **Edge**: Full support
- **Internet Explorer**: Not supported (uses ES6+ features)

## 🤝 Contributing

We welcome contributions! Here's how you can help:

1. **Report Bugs**: Use the issue tracker to report bugs
2. **Suggest Features**: Propose new features or improvements
3. **Submit Code**: Fork the repository and submit pull requests
4. **Improve Documentation**: Help improve this README or add comments

### Development Guidelines

- Follow the existing code style
- Add comments for complex logic
- Test your changes thoroughly
- Update documentation as needed

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- **p5.js**: For the amazing graphics library
- **Vite**: For the fast build tool
- **Nature**: For the inspiration behind this project

## 📞 Support

If you have questions or need help:

1. Check this README first
2. Look at the browser console for error messages
3. Create an issue in the repository
4. Contact the development team

---

**Happy Coding and Nature Creating! 🌿✨**