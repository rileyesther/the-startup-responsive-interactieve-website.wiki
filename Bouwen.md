Bij het maken van deze website heb ik besloten me meer te richten op het gebruik van JavaScript dan op iets anders. De reden hiervoor is omdat ik deze taak wilde gebruiken om mezelf echt uit te dagen op de gebieden waar ik me het zwakst voelde. Het feit dat we bij deze taak te horen kregen dat onze klant alleen maar wilde zien waartoe we in staat waren en hoe ver we zouden komen binnen onze tijdsspanne, hielp me vrij snel realiseren dat ik me meer wilde richten op de functionaliteit van de website dan op het ontwerp.

Met HTML ben ik in staat geweest om een


**drop down menu** :



```html
<div class="dropdown" onclick="toggleDropdown()">
    <div class="dropdown-btn">Filter <span class="arrow">&#9662;</span></div>
    <div class="dropdown-content" onmouseleave="closeDropdown()">
        <a href="#" onclick="selectFilter('A-Z')" onmouseover="highlightOption(this)" onmouseout="unhighlightOption(this)">Digital Banking</a>
        <a href="#" onclick="selectFilter('recent')" onmouseover="highlightOption(this)" onmouseout="unhighlightOption(this)">Digital Onboarding</a>
        <a href="#" onclick="selectFilter('viewed')" onmouseover="highlightOption(this)" onmouseout="unhighlightOption(this)">Digital Lending</a>
        <a href="#" onclick="selectFilter('viewed')" onmouseover="highlightOption(this)" onmouseout="unhighlightOption(this)">Digital Assist</a>
        <a href="#" onclick="selectFilter('viewed')" onmouseover="highlightOption(this)" onmouseout="unhighlightOption(this)">Digital Engage</a>
    </div>
</div>
```
**corresponding java.script code**:


```javascript
document.addEventListener("DOMContentLoaded", function () {

    // Function to toggle the dropdown
    function toggleDropdown() {
        var dropdownContent = document.querySelector(".dropdown-content");
        dropdownContent.classList.toggle("show");
    }

    // Attach the toggleDropdown function to the dropdown button click event
    var dropdownBtn = document.querySelector(".dropdown-btn");
    dropdownBtn.addEventListener("click", toggleDropdown);

    // Function to highlight an option on mouseover
    function highlightOption(element) {
        element.classList.add("highlight");
    }

    // Function to remove highlight on mouseout
    function unhighlightOption(element) {
        element.classList.remove("highlight");
    }

    // Placeholder function for selecting a filter
    function selectFilter(filter) {
        // Your implementation here
    }

    // Close the dropdown when clicking outside of it
    window.addEventListener("click", function (event) {
        if (!event.target.matches(".dropdown-btn")) {
            var dropdownContent = document.querySelector(".dropdown-content");
            if (dropdownContent.classList.contains("show")) {
                dropdownContent.classList.remove("show");
            }
        }
    });
});
```


 **mobile menu**

```html
<div class="menu-icon" onclick="toggleMenu()">
    <span class="bar"></span>
    <span class="bar"></span>
    <span class="bar"></span>
</div>

<div class="mobile-menu">
    <div class="mobile-menu-links">
        <a href="#" class="header-link" onclick="toggleMenu()">Product</a>
        <a href="#" class="header-link" onclick="toggleMenu()">Developers</a>
        <a href="#" class="header-link" onclick="toggleMenu()">Documentation</a>
        <a href="#" class="header-link" onclick="toggleMenu()">Delivery</a>
        <a href="#" class="header-link" onclick="toggleMenu()">Learning</a>
    </div>
</div>
```

**corresping java.script code**:

```javascript
function toggleMenu() {
    const mobileMenu = document.querySelector('.mobile-menu');
    mobileMenu.style.display = (mobileMenu.style.display === 'block' || mobileMenu.style.display === '') ? 'none' : 'block';
}
```

**scroll to top button**
## Scroll-to-Top Function

```javascript
document.addEventListener("DOMContentLoaded", function () {
    var scrollToTopBtn = document.getElementById('scrollToTopBtn');

    window.addEventListener('scroll', function () {
        if (document.body.scrollTop > window.innerHeight * 2 || document.documentElement.scrollTop > window.innerHeight * 2) {
            scrollToTopBtn.style.display = 'block';
        } else {
            scrollToTopBtn.style.display = 'none';
        }
    });

    scrollToTopBtn.addEventListener('click', function () {
        document.body.scrollTop = 0;
        document.documentElement.scrollTop = 0;
    });
});
```
