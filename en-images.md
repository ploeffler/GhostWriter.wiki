<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke-dark.svg"><img src="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke.svg" alt="GhostWriter" width="240"></picture>

[Deutsch](de-images) · [English](en-images) · [Website with search](https://ploeffler.github.io/GhostWriter/documentation/en/images.html)

**Program version 0.6.0**

<a name="images-and-visual-references"></a><h1>Images and visual references</h1>
<p><a href="de-images" hreflang="de" lang="de">Deutsch</a> · English</p>
<p><strong>GhostWriter is not intended for photo books or picture-led collections. One scene corresponds to one section, with at most one media item per section.</strong> <a href="en-media">Media within a section</a> specifies the six positions, text wrapping and percentage width slider. These new layout controls and the technical item limit are not implemented yet.</p>
<a name="purpose-and-scope"></a><h2>Purpose and scope</h2>
<p>This requirement applies to every GhostWriter book and book type. It extends the existing illustration feature (#54) with separate management of uploaded images that may serve as visual references in later generation assignments.</p>
<p>This specification describes intended product behavior. It does not claim the complete reference-image workflow is already implemented.</p>
<a name="two-separate-roles"></a><h2>Two separate roles</h2>
<p>An image can have either or both roles:</p>
<ul>
<li><strong>Book image / illustration:</strong> Intended for the manuscript or an edition.</li>
<li><strong>Visual reference:</strong> A model for a later generation assignment, such as preserving the appearance of a person, character, place, object, costume or recurring scene.</li>
</ul>
<p>The roles are independent. Uploading a photograph does not automatically make it a book illustration or a generation reference. Existing illustration management and approval for book editions remain separate.</p>
<a name="uploading-later"></a><h2>Uploading later</h2>
<p>Images must be uploadable at any point after a book project is set up, not only during initial setup.</p>
<p>The user can associate an image with:</p>
<ul>
<li>A person or character.</li>
<li>A place.</li>
<li>An object.</li>
<li>A scene or situation.</li>
<li>A chapter or section.</li>
<li>The whole book project.</li>
<li>Several suitable elements.</li>
</ul>
<p>Multiple images can share an association. Existing images must be replaceable, supplemented, deactivated or reassigned without changing past assignments and their history.</p>
<a name="metadata-and-approval"></a><h2>Metadata and approval</h2>
<p>Record at least:</p>
<ul>
<li>Stable image ID and file path.</li>
<li>Original filename.</li>
<li>Associated project elements.</li>
<li>Role(s): illustration, visual reference or both.</li>
<li>Brief description of visible content and intended reference purpose.</li>
<li>Origin, such as an original photograph, supplied file or licensed source.</li>
<li>Known authorship, licensing and consent information.</li>
<li>Upload time and status.</li>
</ul>
<p>Visual references require separate, explicit decisions:</p>
<ol>
<li><strong>Stored only:</strong> Project material that is not used automatically.</li>
<li><strong>Approved as a reference:</strong> May be offered for suitable assignments and used after selection.</li>
<li><strong>Deactivated / withdrawn:</strong> Retained in history but excluded from new assignments.</li>
</ol>
<p>Upload alone never grants approval. Images of people require particular attention to consent, usage rights and the purpose specified by the user.</p>
<a name="use-in-generation"></a><h2>Use in generation</h2>
<p>Before a suitable assignment, GhostWriter shows approved references associated with the selected project element. The user explicitly selects which references apply to that assignment.</p>
<ol>
<li>Identify the assignment and project element, such as “portrait of character X” or “illustration for section 3.2”.</li>
<li>Show suitable approved references.</li>
<li>Let the user select them; association alone does not select an image.</li>
<li>Pass the selected references with the assignment to the image service or generation workflow, if supported.</li>
<li>Record the reference IDs actually used in the assignment log.</li>
<li>Review and explicitly approve the result before including it as a book illustration in the manuscript or edition.</li>
</ol>
<p>If the service does not support image references, say so clearly. Do not claim that an image was actually passed as a reference. A text description can be offered as a substitute, but must be identified as such.</p>
<a name="reuse-and-traceability"></a><h2>Reuse and traceability</h2>
<ul>
<li>Approved references can be selected again in later assignments, including other chapters of the same book.</li>
<li>Association with a character or project element makes an image discoverable; it does not activate automatic use.</li>
<li>Each assignment records its particular selection. Changing an image file or approval status does not change past logs.</li>
<li>The user must be able to select multiple references individually. GhostWriter must not silently prioritize conflicting or outdated references.</li>
<li>Reference images do not automatically enter typesetting or a published edition.</li>
</ul>
<a name="relationship-to-the-existing-illustration-feature"></a><h2>Relationship to the existing illustration feature</h2>
<p>Feature #54 manages generated or supplied illustrations by section, including draft and approval status for editions. Reference management supplements it rather than replacing it.</p>
<p>Implementation must not simply treat every uploaded reference as an illustration or place it unchecked in <code>chapters/&lt;chapter&gt;/images/</code>. Durable storage and metadata must be coordinated with the existing data model. Existing images and <code>schemas/image.schema.json</code> must not become incompatible retroactively.</p>
<a name="acceptance-criteria"></a><h2>Acceptance criteria</h2>
<ul>
<li>[ ] Images can be uploaded later to any GhostWriter book.</li>
<li>[ ] Images can be associated with people/characters, places, objects, scenes, chapters, sections or the whole project.</li>
<li>[ ] Illustration and reference are separate roles; both may apply.</li>
<li>[ ] Upload and association do not activate reference use.</li>
<li>[ ] Reference approval and selection for a particular assignment require explicit user decisions.</li>
<li>[ ] Generation receives only the references selected for that assignment.</li>
<li>[ ] Unsupported reference transfer is made clear.</li>
<li>[ ] The assignment log records the reference IDs used.</li>
<li>[ ] Withdrawn references are excluded from new assignments while history is preserved.</li>
<li>[ ] References do not enter a manuscript or edition without separate approval.</li>
<li>[ ] The feature applies consistently across all books and is not tied to one project.</li>
</ul>
<hr/>



---

Developed with support from Claude (Anthropic)<br>
Developed with support from Codex (OpenAI)
