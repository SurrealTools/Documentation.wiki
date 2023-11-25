### Signup Cloud
```css

.announcement {
    width: auto;
    padding: 15px;
    text-align: center;
    display: inline-block;
    background-size: cover;
    background-repeat: no-repeat;
    background-position: center top;
    background-color: var(--black-color)
}

g span[gradient],h1 span[gradient] {
    padding-left: 1.5rem;
    padding-right: 1.5rem;
    padding-bottom: .5rem;
    display: inline-block
}

app-modal-cover app-modal-front close,code[text]:before,content,crumb,g,h1,h6,line,pre>code,surreal-icon,surreal-logo {
    display: block
}

blockquote,section[dark] {
    background-color: var(--dark-color)
}

.announcement a {
    animation: move 4s linear infinite;
    background-image: linear-gradient(to right,#ff00a0,#9600ff,#0084ff,#9600ff,#ff00a0);
    background-size: 200% auto;
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent
}

@keyframes move {
    to {
        background-position: 200% center
    }
}

```
```html
<div class="announcement">
	<a>
	<div>
			
		<h4>Click here to sign up to SurrealDB Cloud</h4>
	
	</div>
</a>

<!---->
</div>
```