# Product Gallery with Light/Dark Theme and Hover Effects

A simple, responsive 3-card product gallery built with **HTML, CSS, and JavaScript**.  
Features include **fade-in animations**, **hover effects**, and a **light/dark theme toggle**.

---

## Features

- **3 Product Cards**: Each with an image, title, and description.
- **Hover Effects**: Lift and shadow on hover for a modern look.
- **Fade-in Animation**: Staggered fade-in when the page loads.
- **Light/Dark Theme Toggle**: Switch between light and dark themes with a button.
- **Responsive Layout**: Cards wrap on smaller screens.

---

## Preview

![Gallery Preview](https://via.placeholder.com/600x300?text=Product+Gallery+Preview)

---

## Setup

1. **Clone or download** this repository.
2. Open `index.html` in your browser.
3. No dependencies required — pure HTML/CSS/JS.

---

## Usage

- Click the **"Toggle Theme"** button to switch between light and dark mode.
- Hover over product cards to see lift and shadow effects.
- Cards will fade in sequentially when the page loads.

---

## Customization

1. **Adding More Products**:  
   Duplicate a `.card` div inside the `.gallery` container and update the image, title, and description.

2. **Changing Images**:  
   Replace the `src` attribute of `<img>` with your own product image URL.

3. **Adjusting Fade-in Speed**:  
   Modify the `index * 200` value in the JavaScript fade-in loop to speed up or slow down the animation.

4. **Customizing Colors**:  
   Edit the CSS variables in `:root` for light theme and in `body.dark` for dark theme:
   ```css
   :root {
     --bg-color: #ffffff;
     --text-color: #333333;
     --card-bg: #f0f0f0;
     --card-hover-bg: #e0e0e0;
   }

   body.dark {
     --bg-color: #1e1e1e;
     --text-color: #f0f0f0;
     --card-bg: #2c2c2c;
     --car
