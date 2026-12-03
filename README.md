TECHNICAL EXPLANATION: JAVASCRIPT IMPLEMENTATION (script.js)
Week 3 Frontend Web Developer Internship — Practical Architecture & Code Walkthrough
1. Purpose & Execution Lifecycle
The script.js file transforms a static HTML and CSS interface into a responsive, stateful web application using plain (vanilla) JavaScript without external libraries. It is loaded in index.html using the defer attribute (<script src="script.js" defer></script>) and wrapped inside a DOMContentLoaded event listener. This dual safeguard guarantees that HTML parsing is never blocked and that every target element exists in the Document Object Model (DOM) before JavaScript attempts to select or bind events to it.
2. Feature-by-Feature Code Breakdown
2.1 Responsive Mobile Navigation Toggle
On smaller screens, the navigation bar collapses into a hamburger button (#menuToggle). Clicking this button toggles the .open CSS class on the navigation container (#navMenu), updates the button icon between '☰' and '✕', and synchronizes the aria-expanded attribute for screen-reader accessibility.
const menuToggle = document.getElementById("menuToggle");
const navMenu = document.getElementById("navMenu");

menuToggle.addEventListener("click", () => {
    const isOpen = navMenu.classList.toggle("open");
    menuToggle.setAttribute("aria-expanded", isOpen);
    menuToggle.textContent = isOpen ? "✕" : "☰";
});

2.2 Dark / Light Theme Switcher
Rather than modifying individual inline styles across dozens of elements, the theme toggle switches a single .dark-theme class on document.body. This triggers CSS custom properties (--bg-color, --surface-color, --text-primary) defined in style.css, instantly repainting the entire interface while updating the button label.
const themeToggle = document.getElementById("themeToggle");
themeToggle.addEventListener("click", () => {
    const isDark = document.body.classList.toggle("dark-theme");
    themeToggle.textContent = isDark ? "☀️ Light" : "🌙 Dark";
});

2.3 Dynamic Content Rotator (Frontend Tips)
An array stores curated frontend best practices, and a tipIndex counter tracks the current position. Using the modulo operator ((tipIndex + 1) % tips.length), the index wraps seamlessly back to zero after the final tip. A brief 150-millisecond setTimeout coordinates with CSS opacity transitions so text updates smoothly.
nextTipBtn.addEventListener("click", () => {
    tipIndex = (tipIndex + 1) % tips.length;
    statusBanner.style.opacity = "0";
    setTimeout(() => {
        statusBanner.textContent = tips[tipIndex];
        statusBanner.style.opacity = "1";
    }, 150);
});

2.4 Interactive Sprint Tracker (DOM Creation & Event Delegation)
Users can add tasks via the 'Add Task' button or by pressing the Enter key. The addTask() function trims whitespace, constructs new <li>, <span>, and <button> nodes via document.createElement(), and inserts user input safely via .textContent to prevent Cross-Site Scripting (XSS).
Instead of attaching separate click listeners to every task item, a single listener is attached to the parent <ul> (#taskList) using event delegation. Inspecting e.target determines whether the user clicked the task text (toggling the .completed strikethrough class) or the delete button (removing the <li> node), followed by recalculating remaining active tasks.
taskList.addEventListener("click", (e) => {
    if (e.target.classList.contains("task-text")) {
        e.target.parentElement.classList.toggle("completed");
        updateTaskCount();
    } else if (e.target.classList.contains("delete-btn")) {
        e.target.parentElement.remove();
        updateTaskCount();
    }
});

2.5 Animated FAQ Accordion
Clicking an accordion header closes all open items before toggling .active on the selected item. This single-open pattern keeps the vertical layout compact while CSS transitions animate max-height and rotate the '+' icon by 45 degrees.
2.6 Custom Client-Side Form Validation
When the feedback form is submitted, e.preventDefault() stops the browser from reloading the page. A helper function, setFieldError(), displays field-specific error messages and applies a red .invalid border whenever validation rules fail:
•	Full Name: Requires at least 2 non-whitespace characters.
•	Email Address: Validated against the regular expression /^[^\s@]+@[^\s@]+\.[^\s@]+$/ to ensure proper username, '@', and domain formatting.
•	Comments: Requires a minimum length of 15 characters.
If all checks pass, a personalized confirmation banner appears and feedbackForm.reset() clears the inputs.
3. Summary of JavaScript Methods & Best Practices
Component	Core JS APIs Used	Engineering Principle
Mobile Menu & Theme	classList.toggle(), setAttribute()	Separation of concerns: JS toggles state classes; CSS handles styling.
Tip Rotator	Array modulo indexing, setTimeout()	Smooth asynchronous UI transitions without external animation libraries.
Sprint Task List	createElement(), append(), remove()	Event delegation minimizes memory overhead and supports dynamic nodes.
FAQ Accordion	querySelectorAll(), forEach()	Deterministic state reset ensures clean single-item expansion.
Feedback Form	preventDefault(), RegExp.test(), reset()	XSS-safe textContent output and immediate inline user validation.

