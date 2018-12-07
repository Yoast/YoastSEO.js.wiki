## What does the tree parser do?
The tree parser takes a marked-up text (e.g., HTML, Gutenblocks, Markdown) and transforms it into a tree-like structure of nodes. 

<details>
<summary>Example</summary>
Input:

```html
<section>
	<div>
		This <strong>sentence</strong> <strong class="className" data-extra="pieceOfData">needs to <em>be</em> read</strong> to have value as a sentence.
	</div>
</section>
```

Output:

```js
tree = {
	"children": [
		new StructuredNode( {
			"startIndex": 0,
			"endIndex": 175,
			"children": [
				new StructuredNode( {
					"startIndex": 9,
					"endIndex": 165,
					"children": [
						new Paragraph( {
							"startIndex": 14,
							"endIndex": 159,
							"textContainer": new TextContainer( {
								"text": "This sentence needs to be read to have value as a sentence.",
								"formatting": [
									{
										"tag": "strong",
										"attributes": null,
										"startIndex": 5, // "This ".length
										"startIndex": 13, // "This sentence".length
									},
									{
										"tag": "strong",
										"attributes": {
											"class": "className",
											"data-extra": "pieceOfData"
										},
										"startIndex": 14, // "This sentence ".length
										"startIndex": 30, // "This sentence needs to be read".length
									},
									{
										"tag": "em",
										"attributes": null,
										"startIndex": 23, // "This sentence needs to ".length
										"startIndex": 25, // "This sentence needs to be".length
									}
								]
							} )
						} )
					]
				} ),
			],
		} ),
	],
};
```
</details>

## Elements of the parser structure
The parser structure consists of **Node elements** and a very special **TextContainer**. The `TextContainer` contains plain text together with its markup and it is meant to be used by **Node elements**. The **Node elements** contain all functional blocks of the input text, such as paragraphs, headings, lists, list items, etc. Node elements that serve input to the analysis within YoastSEO.js (e.g., `Paragraph`) necessarily include at least one `TextContainer` within their internal structure. The rest of the node elements (irrelevant for YoastSEO.js analysis) contain no TextContainer (e.g., `Whitespace`).

### TextContainer
The Text element represents a piece of text that can be read by a reader. It contains a plain `text` attribute, which is used for our analysis, and an array of `formatting` elements, that represent phrasing content. Formatting elements contain the `tag` name, `startIndex` and `startIndex` of the formatting element and any attributes that belong to the formatting element. Developed [here](https://github.com/Yoast/YoastSEO.js/issues/2018).

<details>
<summary>Example of a TextContainer</summary>

```HTML
This <strong>sentence</strong> needs to be read to have value as a sentence.
```

```js
new TextContainer( {
	"text": "This sentence needs to be read to have value as a sentence.",
	"formatting": [
		{
			"tag": "strong",
			"attributes": null,
			"startIndex": 5,
			"startIndex": 13,
		},
	]
} )
```

</details>


### Node
A meta-element that encompasses all structural (=node) elements besides TextContainer. It has `type`, `startIndex` and `endIndex` attributes, which these structural elements inherit. Developed [here].(https://github.com/Yoast/YoastSEO.js/issues/2051).

### Paragraph
A node that represents a paragraph of text, will be used for analysis in some assessments. The Paragraph has a `textContainer` with plain text and a markup. It also has a `tag` attrubute. Developed [here](https://github.com/Yoast/YoastSEO.js/issues/2017).

<details>
<summary>Example of a Paragraph</summary>

```html
<p>This is a paragraph.</p>
```

```js
new Paragraph( {
	"type": "paragraph",
	"startIndex": 0,
	"endIndex": 26,
	"tag": "p",
	"textContainer": new TextContainer( {
		text: "This is a paragraph.",
		formatting: [],
	} )
} )					
```

</details>


### Heading
A node that represents a heading in the text, will be used for analysis in some assessments. The Heading has a `textContainer` with plain text and a markup, as well as a `level` attribute. Developed [here](https://github.com/Yoast/YoastSEO.js/issues/2020).

<details>
<summary>Example of a Heading</summary>

```html
<h2>This is a heading.</h2>
```

```js
new Heading( {
	"type": "heading";
	"startIndex": 0;
	"endIndex": 26;
	"level": 2;
	"textContainer": new TextContainer( {
		text: "This is a heading.";
		formatting: [];
	} )
} )					
```

</details>


### StructuredNode
A node that represents a piece of structure that is present in the original text, but is not relevant for the further analysis of the text per se. Talking about HTML, this would encompass things like `<div>`, `<section>`, `<aside>`, `<fieldset>` and other HTML block elements. StructuredNode should have `children`, an array of any Nodes (including StructuredNode itself) and a `tag`. Developed [here](https://github.com/Yoast/YoastSEO.js/issues/2024).

<details>
<summary>Example of a StructuredNode</summary>

```html
<div>
	<p>This is a paragraph.</p>
</div>
```

```js
new StructuredNode( {
	"type": "structuredNode",
	"startIndex": 0,
	"endIndex": 56,
	"tag": "div",
	"children": [
		new Paragraph( {
			"type": "paragraph",
			"startIndex": 24,
			"endIndex": 51,
			"textContainer": new TextContainer( {
				"text": "This is a paragraph.",
				"formatting": [],
			} )
		} )
	]
} )				
```

</details>

### ListItem 
A node that represents an item inside the `List` (see below). `ListItem`s are detected in the text based on HTML tags `<li>` or as multiple `*` signs separated by newlines. A `ListItem` should have `children`, which (just like for `StructuredNode`) can be any Node element (`Paragraph`, `Heading`, `List`, `StructuredNode`), but `ListItem` itself can only be a child of a `List`. If a `ListItem` has just a simple string of text, we make a `Paragraph` around the text (for consistency). Developed [here](https://github.com/Yoast/YoastSEO.js/issues/2021).

<details>
<summary>Example of a ListItem</summary>

```html
<li>Coffee</li>
```

```js
new ListItem({
	"type": "listItem",
	"startIndex": 0,
	"endIndex": 14,
	"children": [ 
		new Paragraph(
			"type": "paragraph",
			"startIndex": 4,
			"endIndex": 9,
			"textContainer": new TextContainer( {
				text: "Coffee",
				formatting: [],
			} )	
		)
	],
} )
```
</details>

### List
A node that represents something that is structured as a list in the text. This can be from the HTML counterparts, `<ul>` and `<ol>`. A `List` can also be created if we find consecutive `<li>` elements or if we find multiple `*` signs separated by newlines. Just like `StructuredNode`, `List` should have `children`, but it can only take one type of children - `ListItem`s. Developed [here](https://github.com/Yoast/YoastSEO.js/issues/2022).

<details>
<summary>Example of a List</summary>

```html
<ul>
  <li>Coffee</li>
  <li>Tea</li>
</ul>
```

```js
new List({
	"startIndex": 0,
	"endIndex": 35,
	"ordered": true,
	"tag": "ul"
	"items": [ 
		new ListItem({
			"type": "listItem",
			"startIndex": 5,
			"endIndex": 18,
			"children": [ 
				new Paragraph(
					"type": "paragraph";
					"startIndex": 9;
					"endIndex": 14;
					"textContainer": new TextContainer( {
						text: "Coffee";
						formatting: [];
					} )	
				)
			],
		} ),
		new ListItem({
			"type": "listItem",
			"startIndex": 19,
			"endIndex": 31,
			"children": [ 
				new Paragraph(
					"type": "paragraph";
					"startIndex": 23;
					"endIndex": 26;
					"textContainer": new TextContainer( {
						text: "Tea";
						formatting: [];
					} )	
				)
			],
		} ) 
	],
} )
```
</details>


### StructuredIrrelevant
A node that represents a piece of structured data from the text that is not relevant for the analysis of the text. Example from HTML for this includes `<script>`, `<style>` and `<pre>`. Besides all the `Node`-specific attributes, `StructuredIrrelevant` also has a `tag` attribute and a `content` attribute, which is simply a copy of all the text within its block. Developed [here](https://github.com/Yoast/YoastSEO.js/issues/2025).

<details>
<summary>Example of a StructuredIrrelevant</summary>

```html
<script>This is a StructuredIrrelevant.</script>
```

```js
new StructuredIrrelevant( {
	"type": "structuredIrrelevant",
	"startIndex": 0,
	"endIndex": 48,
	"tag": "script",
	"content": "This is a StructuredIrrelevant.",
} )					
```

</details>

### Whitespace
The Node that represents a bit of whitespace and has no impact on the text analysis. It is still unclear if this node is needed, though, given that we save `startIndex` and `endIndex` for every node. Similarly to `StructuredIrrelevant`, `Whitespace` has a `content` attrubute. Developed [here](https://github.com/Yoast/YoastSEO.js/issues/2027).

<details>
<summary>Example of a Whitespace</summary>

```html
\t
```

```js
new Whitespace( {
	"type": "whitespace",
	"startIndex": 0,
	"endIndex": 2,
	"content": "\t",
} )					
```

</details>
