<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke-dark.svg"><img src="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke.svg" alt="GhostWriter" width="240"></picture>

[Deutsch](de-media) · [English](en-media) · [Website with search](https://ploeffler.github.io/GhostWriter/documentation/en/media.html)

**Program version 0.6.0**

<a name="media-within-a-section"></a><h1>Media within a section</h1>
<p><a href="de-media" hreflang="de" lang="de">Deutsch</a> · English</p>
<p><strong>GhostWriter is intended for text-led books, not photo books or picture-led collections. One scene corresponds to one section; each section contains at most one media item, such as an illustration or a diagram.</strong></p>
<a name="confirmed-requirements"></a><h2>Confirmed requirements</h2>
<p>The following requirements were confirmed on 8 November 2026. They describe the intended product behaviour. The one-item limit, positioning with text wrapping and width slider have not yet been implemented.</p>
<a name="one-media-item-per-section"></a><h3>One media item per section</h3>
<p>A section represents one scene and may contain no media or exactly one media item. Create a separate section for another scene with another media item. Inserting the same image more than once still counts as multiple placements and exceeds the limit.</p>
<p>Stored alternatives and reference-only images are not manuscript placements. Reference approval, selection for an individual generation request and approval for book publication remain separate decisions. See <a href="en-images">images and visual references</a>.</p>
<p><strong>To show a standalone media item before or after a text section:</strong> Create a separate section containing only that image or diagram, and place it immediately before or after the relevant text section in the outline. It remains a separate section with at most one media item; image and section approvals still apply.</p>
<a name="position-and-text-wrapping"></a><h3>Position and text wrapping</h3>
<p>The media item sits <strong>within the section text, with text wrapping</strong>, rather than in a separate photo-book page layout. Six positions are available in the intended design:</p>
<table>
<thead>
<tr>
<th>Vertical</th>
<th>Left</th>
<th>Centre</th>
<th>Right</th>
</tr>
</thead>
<tbody>
<tr>
<td>Top</td>
<td>top left</td>
<td>top centre</td>
<td>top right</td>
</tr>
<tr>
<td>Bottom</td>
<td>bottom left</td>
<td>bottom centre</td>
<td>bottom right</td>
</tr>
</tbody>
</table>
<p>Position refers to the section. Fixed placement at the top or bottom page margin was not requested. Text wrapping at the chosen size and position must be tested in the supported output formats.</p>
<a name="size-as-a-percentage-of-page-width"></a><h3>Size as a percentage of page width</h3>
<p>A <strong>slider with a percentage display</strong> adjusts the item's width relative to the usable page width inside the margins. Height scales proportionally, preserving the aspect ratio. For a reflowable e-book, the equivalent reference is the usable reading width.</p>
<p>Position and width jointly determine text wrapping. Insufficient print resolution and unreadable diagram labels must be reported. Choosing a layout size neither grants image approval nor replaces explicit confirmation where stored image files need resizing. Layout size and the original file are different things.</p>
<a name="findings-from-the-local-acceptance-test"></a><h2>Findings from the local acceptance test</h2>
<table>
<thead>
<tr>
<th>Part</th>
<th>Actual state</th>
</tr>
</thead>
<tbody>
<tr>
<td>Illustration and reference image</td>
<td>Import, selection, reference logging and approval gates exist.</td>
</tr>
<tr>
<td>Labelled diagram</td>
<td>Can be created separately and imported as PNG; the general image prompt currently forbids text.</td>
</tr>
<tr>
<td>At most one media item</td>
<td>No technical guard yet: the negative test with two images in one section was accepted.</td>
</tr>
<tr>
<td>Position and text wrapping</td>
<td>Not implemented; images currently use the full text width.</td>
</tr>
<tr>
<td>Width slider</td>
<td>No control in the image form yet; output uses a fixed <code>width=100%</code>.</td>
</tr>
<tr>
<td>Media-only section in PDF</td>
<td>Content is exported, but heading and image can separate across pages. Draft warnings can also detach from their images.</td>
</tr>
<tr>
<td>Alternative text</td>
<td>Stored, but DOCX and EPUB currently receive the caption rather than the full alternative description.</td>
</tr>
</tbody>
</table>
<p>Before implementation is complete, test all six positions, size changes, page breaks and text wrapping in PDF, DOCX and EPUB. Unsupported settings must be reported. Successful saving alone does not demonstrate correct placement.</p>
<p><a href="en-lifecycle">Book lifecycle</a> · <a href="en-writing">Creation cycle</a> · <a href="en-saving">Saving and approving</a></p>
<hr/>



---

Developed with support from Claude (Anthropic)<br>
Developed with support from Codex (OpenAI)
