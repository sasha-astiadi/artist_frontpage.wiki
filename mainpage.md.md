## Editing Your Main Page

The main page of your Artist Frontpage template is where you can showcase your personal information, social links, and artwork releases. To make the main page your own, you'll need to edit the HTML code in the `index.html` file. Below, we'll guide you through the key elements you can customize.

**1. Personal Information:**

The HTML code allows you to customize your name and add a brief description. Find the following section in the `index.html` file:

```html
<div class="hero-content">
    <h1> </h1>
    <p class="hero-job">
        <span>
            <a href="YOUR_WEBSITE_OR_SOCIAL_MEDIA_LINK" target="_blank">YOUR LINK
            </a>
        </span>
    </p>
    <!-- Add more lines for additional links if needed -->
</div><!-- /.hero-content -->
```

Replace the `<h1>` tag with your name and the links and descriptions within the `<p>` tags with your preferred information.

**2. Navigation Menu:**

You can customize the navigation menu by updating the links and labels. Locate the following section:

```html
<!-- Navigation -->
<ul class="nav navbar-nav navbar-right">
    <li class="page-scroll"><a href="#top">HOME</a></li>
    <li class="page-scroll"><a href="#works">RELEASES</a></li>
    <li class="page-scroll"><a href="#social">SOCIAL</a></li>
</ul><!-- /.navbar-nav -->
```

Modify the `href` attribute to link to the desired sections or external websites, and update the text within the `<a>` tags to change the menu labels.

**3. Artwork Releases:**

The template includes a section to showcase your releases. To change the content, replace the sample data. Locate the section with the "RElEASES" heading:

```html
<!-- Portfolio/Works section --> 
<section class="site-section section-works" id="works">
    <div class="container">
        <h2>RElEASES</h2>

        <div class="portfolio">
            <!-- Customize your artwork releases here -->
        </div>
    </div>
</section><!-- /.section-works -->
```

Within the `<div class="portfolio">`, you can add and customize your artwork releases. Follow the existing structure to add images, titles, and details.

**4. Social Links:**

You can add your social media links to the "Social Networks" section. Locate the section with social links:

```html
<!-- Social Networks section --> 
<section class="section-networks blue-bg" id="social">
    <div class="container">
        <a href="YOUR_SPOTIFY_URL" target="_blank" class="rectangle">
            <i class="fa fa-spotify"></i>
        </a>
        <!-- Add more social links as needed -->
    </div>
</section><!-- /.section-networks -->
```

Replace the `href` attributes with your social media profile URLs. Add or remove social links as required.

By following these steps, you can make your Artist Frontpage template unique to your style and preferences. Make sure to save your changes and preview your website to see the updates in action. Enjoy customizing your main page!