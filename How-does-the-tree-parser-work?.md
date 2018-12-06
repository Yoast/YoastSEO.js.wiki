## What does the tree parser do?
The tree parser takes a marked-up text (e.g., HTML, Gutenblocks, Markdown) and transforms them into a tree-like structure of nodes. 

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
	children: [
		new StructuredNode( {
			startIndex: 0;
			endIndex: 175;
			children: [
				new StructuredNode( {
					startIndex: 9;
					endIndex: 165;
					children: [
						new Paragraph( {
							startIndex: 14;
							endIndex: 159;
							textContainer: new TextContainer( {
								text: "This sentence needs to be read to have value as a sentence.",
								formatting: [
									{
										tag: "strong",
										attributes: null,
										start: 5, // "This ".length
										end: 13, // "This sentence".length
									},
									{
										tag: "strong",
										attributes: {
											class: "className",
											"data-extra": "pieceOfData"
										},
										start: 14, // "This sentence ".length
										end: 30, // "This sentence needs to be read".length
									},
									{
										tag: "em",
										attributes: null,
										start: 23, // "This sentence needs to ".length
										end: 25, // "This sentence needs to be".length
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
The parser structure consists of **Node elements** and a very special **TextContainer**. The **TextContainer** contains plain text together with its markup and it is meant to be used by **Node elements**. The **Node elements** contain all functional blocks of the input text, such as paragraphs, headings, lists, list items, etc. Most node elements necessarily include at least one textContainer within their internal structure and they serve input to the analysis within YoastSEO.js (e.g., Paragraph). Other node elements are irrelevant for YoastSEO.js analysis and might contain no TextContainer (e.g., Whitespace).

### TextContainer
The Text element represents a piece of text that can be read by a reader. It contains a plain `text` attribute, where the text is taken from for our analysis, and an array of `formatting` elements, that represent phrasing content. Formatting elements contain the `tag` name, `start` and `end` of the formatting element and any attributes that belong to the formatting element. Developed [here](https://github.com/Yoast/YoastSEO.js/issues/2018).

<details>
<summary>Example of a TextContainer</summary>

```HTML
This <strong>sentence</strong> needs to be read to have value as a sentence.
```

```js
new TextContainer( {
	text: "This sentence needs to be read to have value as a sentence.",
	formatting: [
		{
			tag: "strong",
			attributes: null,
			start: 5,
			end: 13,
		},
	]
} )
```

</details>


### Node
A meta-element that encompasses all structural elements besides TextContainer. It has `type`, `start` and `end` attributes, which these structural elements inherit. Developed [here](https://github.com/Yoast/YoastSEO.js/issues/2051).

### Paragraph
A node that represents a paragraph of text, will be used for analysis in some assessments. The Paragraph has a `textContainer` with plain text and a markup. It can also register Paragraph-specific information (e.g., tags), if needed in the future. Developed [here](https://github.com/Yoast/YoastSEO.js/issues/2017).

<details>
<summary>Example of a Paragraph</summary>

```html
<p>This is a paragraph.</p>
```

```js
new Paragraph( {
	type: "paragraph"
	startIndex: 0
	endIndex: 26
	new TextContainer( {
		text: "This is a paragraph."
		formatting: []
	} )
} )					
```

</details>


### Heading
A node that represents a heading in the text, will be used for analysis in some assessments. The Heading has a `textContainer` with plain text and a markup and a `level` attribute. Developed [here](https://github.com/Yoast/YoastSEO.js/issues/2020).

<details>
<summary>Example of a Heading</summary>

```html
<h2>This is a heading.</h2>
```

```js
new Heading( {
	type: "heading"
	level: 2
	startIndex: 0
	endIndex: 26
	new TextContainer( {
		text: "This is a heading."
		formatting: []
	} )
} )					
```

</details>


### StructuredNode
A node that represents a piece of structure that is present in the original text, but is not relevant for the further analysis of the text. Talking about HTML, this would encompass things like `<div>`, `<section>`, `<aside>`, `<fieldset>` and other HTML block elements. StructuredNode can have a `textContainer` and/or `children`, an array of any Nodes (including StructuredNode itself). Developed [here](https://github.com/Yoast/YoastSEO.js/issues/2024).

<details>
<summary>Example of a StructuredNode</summary>

```html
<div>
	This is a sentence.
	<p>This is a paragraph.</p>
</div>
```

```js
new StructuredNode( {
	type: "structuredNode"
	startIndex: 0;
	endIndex: 56;
	children: [
		new TextContainer( {
			text: "This is a sentence."
			formatting: []
		} )
		new Paragraph( {
			type: "paragraph"
			startIndex: 24
			endIndex: 51
			new TextContainer( {
				text: "This is a paragraph."
				formatting: []
			} )
		} )
	]
} )				
```

</details>


### List: #2022
### ListItem: #2021
### StructuredIrrelevant: #2025
### Whitespace: #2027
