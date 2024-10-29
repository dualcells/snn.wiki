# Notes from Service Portal Fundamentals

## Create a theme

1. Create a Style Sheet 
    1. **All** > `sp_css.list`,
    1. Select **New**,
    1. Specify a name. e.g., *myStyle.css*,
    1. Add declarations to the CSS field,
    1. Submit record
1. Create a Theme
    1. **All** > `sp_theme.list`,
    1. Select **New**,
    1. Specify values:
        1. Name, e.g., *My Theme*,
        1. Header, e.g. *Employee Centre Header*
        1. Fixed Header `To FAFO`
        1. Fixed Footer `To FAFO`
    1. Add declarations to the CSS variables field
    1. Save record
    1. Link style sheet -> CSS Includes -> New
        1. Specify Name, Source, Style sheet
1. Check your work!
    1. Use theme on an existing portal to try it.

## // Lab resources

### // Style Sheet

``` css
/* *************************** */
/* Cloud Dimensions Hyperlinks */  
/* *************************** */

a {color: #2d80c3;}
a:visited {color: #2d80c3;}
a:hover {color: #ece5de;}
```

### Theme

``` css
/* ************* */
/* CSS variables */
/* ************* */


/* CLOUD DIMENSIONS OFFICIAL COLORS */
$cloud-Primary: #2d80c3;
$cloud-Secondary: #ebf2f4;
$cloud-CloudWhite: #ece5de;
$cloud-CloudBlack: #323232;

/* ELEMENT SPECIFIC CSS */
$sp-tagline-color: $cloud-CloudWhite !default;
$navbar-inverse-bg: #000000 !default;
$sp-navbar-divider-color: #000000 !default;
$navbar-inverse-link-color: $cloud-CloudWhite !default;
$navbar-inverse-link-hover-color: $cloud-Primary !default;
$body-bg: $cloud-Secondary !default;
```

## Create a new portal record

1. Visit  Service Portals > Portal
    1. **All** > `sp_portal.list`,
    1. Configure a new record,
        1.Title, URL Suffix, Default, Main menu,
        Theme
    1. Add a logo file
    1. Select Related List > Knowledge Bases to include,
    1. Select Related List > Catalogs to include,
    1. Select Related List > Taxonomy to include

## Add a web font

1. Find a font
    1. Visit fonts.google.com,
    1. Pick one > Get embed code,
        1. Example: [https://fonts.googleapis.com/css2?family=Lobster&display=swap](https://fonts.googleapis.com/css2?family=Lobster&display=swap)
1. Link font to a theme
    1. Create a style sheet [Name, Source, CSS file URL]
    1. Select Related List > CSS Includes
    1. Add reference in a CSS variable for the theme

### Font

``` css
h1,h2 {
    font-family: 'Lobster', cursive;
}
```

## Create a new page

1. Open Service Portal > Service Portal Configuration
1. Open the Designer
1. Select a portal
1. Select the **Add a new Page link**
    1. Specify a title and ID then submit
1. Add containers, rows, and columns to the page
