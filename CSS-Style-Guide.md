

# CSS Guidelines

## General Rules

* Make your CSS readable
* Make your CSS consistent
* Make your class names malleable
* Minimize the specificity weight of your selectors
* Use CSS for presentation and HTML for content
* Use CSS for presentation and JavaScript for Behavior
* Use the right value types for the job
* Leverage patterns
* Code Well

### Readable

Put properties and values on the same line, with the exception of multiple valued values, such as multiple shadows or background images, which should be divided so each comma separated value is on its own line

	// BAD
	font-weight:
		bold;				
    box-shadow: inset 1px 1px 5px currentColor, inset -1px -1px 5px currentColor, 1px 1px 5px currentColor, -1px -1px 5px currentColor;

	// GOOD
	font-weight: bold;
    box-shadow: inset 1px 1px 5px currentColor,
		inset -1px -1px 5px currentColor,
        1px 1px 5px currentColor,
        -1px -1px 5px currentColor;
        
Use all lowercase: only class names and IDs are case sensitive

	// Bad
	TD {
		FONT-WEIGHT: BOLD;
	}
	// Good
	td {
		font-weight: bold;
	}

Add a space after the property value delimiting colon (:):

	.sample-class {
		// BAD
		font-weight:bold;

		// GOOD
		font-weight: bold;
	}

Add a space between the CSS selector and the curly brace:

	// BAD
	.sample-class{
	}

	// GOOD
	.sample-class {
	}

Add a new line after each CSS selector for multiple selector rules, though related selectors can be on the same line:

	// BAD
	.sample-class, .another-class {
	}

	// GOOD
	.sample-class,
	.another-class {
	} 

Put each property: value declaration on its own line:

	// BAD
	.sample-class {
		font-weight: bold; line-height: 2em;
	}

	// GOOD
	.sample-class {
		font-weight: bold;
		line-height: 2em;
	}

The one exception to the above, is with generated content, to create a container the same size as it's parent, doing the following is OK:

	// Acceptable
	.sample-class:before {
		content: '';
		top: 0; right: 0; bottom: 0; left: 0;
	}

Add new lines between the curly braces and the declarations:

	// BAD
	.sample-class { font-weight: bold; }

	// GOOD
	.sample-class {
		font-weight: bold;
	}

The exception to this rule is when you have a series of sprite positions or generated content values to declare:

	// ACCEPTABLE
		.text-email     { content: '(email)';}
	    .text-pdf       { content: '(PDF)';}
	    .text-word      { content: '(DOC)';} 
	    .text-telephone { content: '\2706';}

End each property: value declaration with a semicolon. Pretend the last colon in a declaration block is required.

	// BAD:
	.sample-class {
		font-weight: bold
	}

	// GOOD:
	.sample-class {
		font-weight: bold;
	}


### Comments: 

When using Sass, use single line comments instead of the standard CSS multi-line comments. Multiline comments are preserved in the SCSS file's CSS output while single-line comments are removed. This is *not* CSS best practices.

	.sample-class { 
		// This is a comment only in Sass
	}

## Consistent

* Be consistent with naming conventions.
* Be consistent with value types (see values)
* Develop a pattern library, and stick with it - this ensures consistency.
* Be consistent by doing everything listed in these guidelines consistently

### Pattern Library

Be consistent by relying pattern already  in your pattern library instead of rewriting markup and CSS. Use the pattern library when you can. Update the pattern library when you get a new pattern. Push back to the UX designer if their design doesn't make proper use of pattern library designs.

### Property order

Use logical property order throughout your stylesheets. Add CSS properties in logical, related groups. Generally the ordering of the groups goes from outside to inside, general to specific.

.sample-class {
	display: none; // display
	position: relative; // positioning
	margin: 5px; // box model
	border: 1px solid black; // box model
	padding: 5px; // box model
	height: 2em; // box model
	width: 3em; // box model
	color: black; // typography
	font-weight: bold; // typography
}

### Naming Conventions

Your class names should reflect what type of thing an element with that class does, not the appearance. Your `.left-button` may not always be on the left.

		<!-- bad -->
		<a class="btn btn-green btn-large btn-arrow btn-arrow-down btn-right">Do this</a>
		 
		<!-- ok -->
		<a class="cta">Do this</a>
		
		<!-- good -->
		<button class="cta">Do this</button>

In the above scenario, the call to action button should be a button with the appearance of the main call to action. This button may be styled differently when it is in the header versus sidebar versus main area of the document. Your modular CSS should determine the styles, not a list of classes with names based on the current design that may be wrong in a new design, or if the modules appears elsewhere on the page or in a widget on someone else's website.

Your main call to action may be large, green, with an arrow on the right side that points down in the header, but may be yellow with no arrow in the main content area and be small, red with a left up arrow if it occurs in the footer. By using modular CSS, we can use CSS to style it differently depending on where it is located within your UI, without altering the HTML. Your button can be dropped into the markup anywhere. 

Also, the text should be correctly formatted based on it's meaning, not the design. In this case we can use text-transform: uppercase; in the current UI, and we don't need to touch the HTML if the design changes, which it will.

Use dash-notation names: As Visa uses OOCSS type style names, use dashed-class-names instead of camelCaseClassNames.

## Selectors & Specificity

Keep the specificity of your CSS selectors as low as possible to make it more manageable and more easily overwritten. See Specifishity Chart

Avoid !important: Only use !important proactively. If you ever use i!important, add a comment explaining what it's used to override. More details in the SCSS Guidelines on !important. You can chain classes or IDs together if you must increase specificity. If you do, always include a comment to explain the exception.

	// BAD
	.error {
		background-color: $warning !important;
	}
	 
	// GOOD
	.error.error.error {
		background-color: $warning;
	}

* Make selectors as only as specific as necessary and not any more. 
* The more global the selector, the more consistent the site will look. 
* The lower the specificity the easier to override.
* Minimize or even avoid the use of id's within your selectors
* Limit nesting selectors. Restrict Sass nesting to 3 levels deep

#### Avoid qualifying classes

When it comes to performance, parsing CSS is super fast. Focus on optimizing your media, your DNS, your latency and your JavaScript first. But, if you're curious, browsers read CSS selectors from right-to-left. The more selectors you include in a declaration, the harder it is to overwrite due to specificity, but also the longer it takes to run because it checks each section of the selector from right to left, going up the DOM tree in the case of descendant selectors.


#### CSS instead of HTML

Use text-transform in your CSS instead of uppercasing markup. Your design might change, while the content remains the same.

#### CSS instead of JavaScript

* Use CSS for animation
* Use CSS for transitions
* Use CSS for hover effects

Change CSS property values by changing, adding or removing classes in with JavaScript, defining the classes in your CSS. You should not have any styles in your JavaScript

#### Value Units

Generally, you want to use relative instead of absolute values whenever possible. 

For length values, if the value is `0`, list the value as 0. If the length is 0px, 0em, 0rem, etc. simply use 0. 

If the value is an angle (like degrees in transforms or gradients) or a duration of time  which are not lengths  use the appropriate unit.

	p {
	  margin: 0;
	  padding: 0; 
	  transition-duration: 0ms;
	  transform: rotate(0deg);
	} 

It's best to not declare font-size in your CSS, as everyone should be inheriting font sizes from the global CSS included and the designers should be using the font-sizes from our design patterns, and everyone should be using ui-responsive component for their font size names.

When using the variables from UI-Responsive, the rem unit is used for font-size, with the em fallback for IE8, if you are including font-size. The best way to write it is as:

	.sample-class {
	    font-size: 1.1em;
	    font-size: 1.1rem;
	}

But with UI-responsive you write:

	.sample-class {
	    @font(small);
	}

Which creates an output of:

	.sample-class {
	    font-size: 12px;
	    font-size: 0.75rem;
	}

Remember browsers ignore lines they don't understand, so IE8 will ignore the rem statement
and CSS declarations override previous declarations if the specificity and property are the same, so rem will overwrite px or em in the above examples in all rem supporting browsers.

Similarly, the font-size for the document should be declared on the root element, in our case, the <html> element or :root, rather than on the <body>. The suggested font size is 1em. Your rem values will be relative to that root font-size.

	html,
	:root {
	    font-size: 1em;
	}
	
You don't need to use units for line-height. If you use units, make sure they are relative, not absolute. Never use the px unit for line-height.

	.sample-class {
		// BAD
		line-height: 32px;
	
		// GOOD
		line-height: 2;
	}
	
Use relative instead of absolute values whenever possible

	// BAD
    font-size: 16px;
	line-height: 32px;

	// GOOD
    font-size: 1rem;
	line-height: 2;
	
#### Colors 

Use a preprocessor. All colors are declared in UI-Responsive. Use the variable names from the declarations from color variables. See the [color palette](putUrlHere) for colors Consistently use variable names throughout your CSS instead of declaring color values.

You should never be declaring colors. Rather, you should be using the $variables. However, you should know best practices: Use lowercase 6-digit hexadecimal colors when updated the color variable page. It's what `<input type="color">` returns.

	// WRONG
    color: red;
    color: #f00;
    color: #FF0000;
    color: hsl(360, 50%, 100%);

	// RIGHT
    color: #ff0000;
    
In the rest of your coding life, if your preference is for 3-digit or 6-digit, uppercase or lowercase hexadecimal values, named colors, RGB, or HSL, pick whatever your preference is, and stick with it. Be consistent in your color syntax. 

	// WRONG
    $red: red;
    $green: #0f0;
    $blue: #0000FF;
    $purple: hsl(120, 50%, 100%);

	// RIGHT
    $alert: #ff0000;
    $cta-button: #00ff00;
    $secondary-button: #0000ff;
    
Name your color variables based on their purpose, not on their appearance.

## Components Library

* Default to the components or pattern library for colors, font sizes, padding, margins, everything.
* Reset, or rather normalize, your CSS via global templates
* Use SCSS variables for all of your colors, pushing back if the color is not in the variable SCSS. If there is no variable for a color you want to include it means it's not in the color variables document. If it's not in the pattern library, push back. Do we need to add it to the pattern library? If so, what is the meaning of the color in our UX? If valid, add to pattern library and update _variables.scss in `ui-responsive`

## Best Practices

`currentColor` is a CSS value that means the color value of the text currently. It is supported in all browsers starting with IE9. Leverage currentColor to create more robust styles.

Use `box-sizing: border-box` liberally

	html {
	  box-sizing: border-box;
	}

	*, *:before, *:after {
	  box-sizing: inherit;
	}

Use shorthand property values when available, with the exception of `background`. Shorthand properties reset all properties not included in the shorthand back to their default values, which, in the case of background, is something that you might want to avoid.

	// TOO VERBOSE
	.some-class {
		animation-name: someAnimation;
		animation-duration: 200ms
		animation-timing-function: steps(5, end);
		animation-iteration-count: infinite;
		animation-direction: alternate;
		animation-play-state: paused;
		animation-delay: 50ms;
		animation-fill-mode: both;
	}


	// BETTER
	.some-class {
		animation-name: someAnimation 200ms steps(5, end) 50ms infinite alternate both paused;
	}

Avoid using keywords in your CSS strings or identifiers, as the might lead to hard to find bugs. For example, don't name your animation `running`, as the CSS parser will assume that is your value for `animation-play-state` and will fail to know you meant the running keyframe animation.

### Hiding content:

To hide stuff visually and from screen readers use `display: none;` Just remember to remove the `hide` class instead of doing a `show` class with a `display: block;` as not all elements are by default `block`. Some are `inline`, `table-cell`, `list-item` or even `grid` or `flex`.

	// Hides from everyone: sighted and screenreader users. 
	.hide {
		display: none;
	}

To hide stuff from sighted users, but have it available for screen readers, we clip the content position absolutely, and make it tiny (Note: add this to ui-responsive). This means screen readers will still 'see' it, and, if there is focusable content, keyboard users will be able to tab into it. So, in addition to making it visually hidden, you may want to unhide it for sited users when it receives focus:

	// content on page, but not visible to sighted user
	.visually-hidden {
	    position: absolute;
	    height: 1px;
	    width: 1px;
		padding: 0;
		margin: -1px;
	    overflow: hidden;
		clip: rect(0 0 0 0);
	}
	 
	// Visible when focused
	.visually-hidden.focusable:focus,
	.visually-hidden.focusable:active {
	    position: static;
	    height: auto;
	    width: auto;
		margin: 0;
	    overflow: visible;
		clip: auto;
	}

User can't 'click' into it since it isn't visible, but they can navigate into it with keyboard or screenreader.

The `visually-hidden` class is the opposite of aria-hidden="true". The CSS above hides it from everyone except screen readers and keyboard users while aria-hidden="true" shows it to sited users (keyboard users or not), but hides it from screen readers. Learn more about [accessibility](linkToAccessiblityGuidelines).
 
