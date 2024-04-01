## FAQ

```html
<article>
			<details class="first">
			  <summary><svg class="rotate" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 448 512"><path d="M256 80c0-17.7-14.3-32-32-32s-32 14.3-32 32V224H48c-17.7 0-32 14.3-32 32s14.3 32 32 32H192V432c0 17.7 14.3 32 32 32s32-14.3 32-32V288H400c17.7 0 32-14.3 32-32s-14.3-32-32-32H256V80z"/></svg>Wat is front end development ?</summary>
			  <blockquote>Een frontend developer ontwerpt en bouwt websites in HTML, CSS en JavaScript. Deze frontend talen leer je bij ons, je hebt dus geen voorkennis nodig.         </blockquote>
			</details>
			<details class="second">
			  <summary><svg class="rotate" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 448 512"><path d="M256 80c0-17.7-14.3-32-32-32s-32 14.3-32 32V224H48c-17.7 0-32 14.3-32 32s14.3 32 32 32H192V432c0 17.7 14.3 32 32 32s32-14.3 32-32V288H400c17.7 0 32-14.3 32-32s-14.3-32-32-32H256V80z"/></svg>Wat is front end development ?</summary>
			  <blockquote>Een frontend developer ontwerpt en bouwt websites in HTML, CSS en JavaScript. Deze frontend talen leer je bij ons, je hebt dus geen voorkennis nodig.         </blockquote>
			</details>
			<details class="third">
			  <summary><svg class="rotate" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 448 512"><path d="M256 80c0-17.7-14.3-32-32-32s-32 14.3-32 32V224H48c-17.7 0-32 14.3-32 32s14.3 32 32 32H192V432c0 17.7 14.3 32 32 32s32-14.3 32-32V288H400c17.7 0 32-14.3 32-32s-14.3-32-32-32H256V80z"/></svg>Wat is front end development ?</summary>
			  <blockquote>Een frontend developer ontwerpt en bouwt websites in HTML, CSS en JavaScript. Deze frontend talen leer je bij ons, je hebt dus geen voorkennis nodig.         </blockquote>
			</details>
		  </article>  
```

```css

		h1 {
			margin-bottom: 1em;
		}

		* {
  			margin: 0;
 		 	padding: 0;
		}

		article {
  			margin: 1em;
		} 


		details {
		border: 0.2em solid black;
		width: fit-content;
		padding: 1em;
		border-radius: 0.5em;
		cursor: pointer;
		margin-bottom: 1em;
		}

		summary {
		list-style-type: none;
		
		}

		summary > .rotate{
		width: 1em;
		margin-right: 1em;
		}

		details[open] {
		border: none;
		}

		details[open] > summary {
		background-color: pink;
		width: fit-content;
		margin-bottom: 1em;
		padding: 1em;
		border-top-left-radius: 1em;
		border-top-right-radius: 1em;
		list-style-type: none;
		margin: -1em;
		}

		details[open] > summary > .rotate {
		transform: rotate(45deg);
		}

		details[open] > blockquote {
		background-color: pink;
		padding: 1em;
		width: 65%;
		
		border-radius: 0em 1em 1em 1em;
		margin: -1em;
		}

		video {
			margin-top: 3em;
		}

		section > details[open] {
			margin-left: 1em;
		}

		details[open] > summary > .first {
			background-color: var(--purple);
		}
```

## Switch

```html

<label class="switch">
    <input type="checkbox">
    <span class="slider"></span>
</label>

```

```css

			.switch {
				margin: 1em;
				display: inline-block;
				width: 7em;
				height: 3em;
				border: 0.2em solid black;
				border-radius: 2em;
				background-color: #D4D4D4;
			}

			input {
				margin: 1em;
				display: none;
			}

			.slider {
				position: relative;
				top: 0.2em;
				left: 0.3em;
				width: 2.5em;
				height: 2.5em;
				display: inline-block;
				border: 0.1em solid black;
				border-radius: 50%;
				cursor: pointer;
				background-color: #fff;
			}

			input:checked + .slider {
				transform: translateX(3.7em);
				transition: 4sec;
			}

			input:checked + .switch {
				background-color: green;
			}

```

## Rating

```html

	<form>
			<section class="rating-stars">
			   <input id="radio1" type="radio" name="star" value="1">
				<label for="radio1"><svg viewBox="0 0 576 512"><path d="M288 0c9 0 17 5 21 14l69 141 153 22c9 2 17 8 20 17s0 18-6 24L434 328l26 156a24 24 0 0 1-35 25l-137-73-137 73c-8 4-18 4-25-2s-11-14-10-23l26-156L31 218a24 24 0 0 1 14-41l153-22 68-141c4-9 13-14 22-14zm0 79-53 108c-3 7-10 12-18 13L99 219l86 85c5 6 8 13 7 21l-21 120 106-57c7-3 15-3 22 1l105 56-20-120c-1-8 1-15 7-21l86-85-118-17c-8-2-15-7-18-14L288 79z"/></svg></label>
				  
				<input id="radio2" type="radio" name="star" value="2">
				<label for="radio2"><svg viewBox="0 0 576 512"><path d="M288 0c9 0 17 5 21 14l69 141 153 22c9 2 17 8 20 17s0 18-6 24L434 328l26 156a24 24 0 0 1-35 25l-137-73-137 73c-8 4-18 4-25-2s-11-14-10-23l26-156L31 218a24 24 0 0 1 14-41l153-22 68-141c4-9 13-14 22-14zm0 79-53 108c-3 7-10 12-18 13L99 219l86 85c5 6 8 13 7 21l-21 120 106-57c7-3 15-3 22 1l105 56-20-120c-1-8 1-15 7-21l86-85-118-17c-8-2-15-7-18-14L288 79z"/></svg></label>
				  
				<input id="radio3" type="radio" name="star" value="3">
				<label for="radio3"><svg viewBox="0 0 576 512"><path d="M288 0c9 0 17 5 21 14l69 141 153 22c9 2 17 8 20 17s0 18-6 24L434 328l26 156a24 24 0 0 1-35 25l-137-73-137 73c-8 4-18 4-25-2s-11-14-10-23l26-156L31 218a24 24 0 0 1 14-41l153-22 68-141c4-9 13-14 22-14zm0 79-53 108c-3 7-10 12-18 13L99 219l86 85c5 6 8 13 7 21l-21 120 106-57c7-3 15-3 22 1l105 56-20-120c-1-8 1-15 7-21l86-85-118-17c-8-2-15-7-18-14L288 79z"/></svg></label>

				<input id="radio4" type="radio" name="star" value="4">
				<label for="radio4"><svg viewBox="0 0 576 512"><path d="M288 0c9 0 17 5 21 14l69 141 153 22c9 2 17 8 20 17s0 18-6 24L434 328l26 156a24 24 0 0 1-35 25l-137-73-137 73c-8 4-18 4-25-2s-11-14-10-23l26-156L31 218a24 24 0 0 1 14-41l153-22 68-141c4-9 13-14 22-14zm0 79-53 108c-3 7-10 12-18 13L99 219l86 85c5 6 8 13 7 21l-21 120 106-57c7-3 15-3 22 1l105 56-20-120c-1-8 1-15 7-21l86-85-118-17c-8-2-15-7-18-14L288 79z"/></svg></label>
			  
				<input id="radio5" type="radio" name="star" value="5">
				<label for="radio5"><svg viewBox="0 0 576 512"><path d="M288 0c9 0 17 5 21 14l69 141 153 22c9 2 17 8 20 17s0 18-6 24L434 328l26 156a24 24 0 0 1-35 25l-137-73-137 73c-8 4-18 4-25-2s-11-14-10-23l26-156L31 218a24 24 0 0 1 14-41l153-22 68-141c4-9 13-14 22-14zm0 79-53 108c-3 7-10 12-18 13L99 219l86 85c5 6 8 13 7 21l-21 120 106-57c7-3 15-3 22 1l105 56-20-120c-1-8 1-15 7-21l86-85-118-17c-8-2-15-7-18-14L288 79z"/></svg></label>
			</section>
		</form>

```

```css

		form {
		padding: 0.5em;

		input[type="radio"] {
			display: none;
		}

		label {
			color: grey;
			cursor: pointer; /* Add cursor pointer for better UX */
		}

		svg {
			fill: var(--green); /* Use fill to change SVG color */
			width: 2em;
		}

		label:hover {
			fill: yellow;
		}

		input[type="radio"]:checked + label svg {
			fill: yellow; /* Change SVG color when radio button is checked */
		}
		}


```