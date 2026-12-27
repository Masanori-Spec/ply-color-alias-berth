# PlyColorAliasBerth

[配布ZIPをダウンロード](./PlyColorAliasBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Make an explicitly identified PLY diffuse vertex RGB triplet readable as the common red/green/blue properties, without changing the mesh's body.**

PLY allows custom property names, but readers differ in which names they recognize as vertex colors. A normal synthetic triangle with uchar diffuse_red, diffuse_green and diffuse_blue imported with its colors in VTK 9.3.20240617. Blender 4.3.2 imported its geometry but had no color attribute. Changing only the three vertex property names to red, green and blue made Blender create the standard point-domain FLOAT_COLOR attribute. This is a compatibility difference in these particular versions, not a requirement that every PLY importer recognize custom diffuse properties.

Diffuse values may also mean other things in a richer material convention. You must explicitly establish that the values are meant to be the vertex RGB codes. The tool does not infer that intent from the presence of a word, data distribution, shader or material.

## Use (Python 3 standard library only)

Run these commands from the extracted archive, choosing new output paths.

~~~sh
python3 ply_color_alias_berth.py audit examples/native/01-binary_little_endian-alias/source.plydata --diffuse-is-rgb
python3 ply_color_alias_berth.py normalize examples/native/01-binary_little_endian-alias/source.plydata output.ply receipt.json --diffuse-is-rgb
python3 ply_color_alias_berth.py restore output.ply receipt.json original.ply
~~~

The synthetic source/restore examples have the suffix .plydata to avoid accidental native imports during the test suite. Ordinary .ply files work in the tool. The normalization requires --diffuse-is-rgb only for the diffuse triplet. A file that already uses the complete standard RGB triplet is unchanged without the flag.

- Audit produces a JSON report only (including header patches, complete payload SHA-256, parsed position/color/face digests and source/candidate hashes).
- Normalize edits exactly the three property-name tokens in the header. It writes a new PLY and JSON receipt. Nothing in the vertex or face payload is re-encoded, nor are other header bytes changed.
- Restore uses the unchanged candidate payload and saved original header to recover the entire original byte stream. It requires the candidate hash and exact semantic replay of both the transformation and receipt to agree.
- Semantic HOLDs produce no files. Existing outputs are never overwritten. Files are written independently (receipt first); an I/O failure can leave a new partial output. Retain the original until both output and receipt are verified; use fresh paths to retry.

## Supported profile

- PLY 1.0, ASCII, binary little endian or binary big endian. Uniform LF or CRLF header. Maximum 8 MB, 32,768-byte header, 50,000 vertices and 50,000 faces.
- One vertex element followed by one face element; vertices have exactly x, y, z (float) and either the three standard uchar RGB names or the three diffuse uchar aliases. Their declaration and record-field order may be arbitrary.
- Faces have one list uchar int vertex_indices property; exactly three distinct valid indices per face. Duplicate triangles and exactly degenerate triangles are held. Coordinates are finite binary32 values within ±1,000,000 as parsed by this bounded parser.
- Only a small passive ASCII comment profile is accepted. Potentially meaningful material/texture/external-file comments, obj_info, other properties or elements, alpha, normals, UVs, face colors, custom lists, mixed or conflicting triplets and missing channels are held. Unknown formats do not get passed through.
- No geometry transforms, welding, triangulation, color-space conversion, alpha inference, lighting or material synthesis. The raw RGB bytes remain the same. Color space is chosen by the receiving application: the Blender test explicitly uses LINEAR, so uchar values map to v/255 with measured binary32 rounding. For sRGB content, choose the appropriate receiving-application import option; this tool does not decide it.
- This is a narrow compatibility helper, not a general PLY validator or importer. It is for ordinary abstract display geometry, not manufacturing, engineering safety or physical simulation.

## Proof of the invariant

For accepted source header H and payload P, the candidate is H' || P. H' differs from H only by replacing the three name tokens diffuse_red/green/blue with red/green/blue. The property types and their order are unchanged. PLY records are decoded according to declaration order, so the coordinates, unsigned color codes, and triangle index list are identical. This statement concerns the explicit interpretation of the source triplet as RGB; it does not equate arbitrary diffuse lighting semantics with displayed RGB.

A compact inverse receipt stores only the original header (base64) and audit report, not a second copy of the body. Restore derives H || P from the candidate's body and then recomputes H' || P; any disagreement in the candidate or receipt is held. The receipt is checked provenance, not authentication or encryption.

## Existing tools and verification

VTK already recognized the tested diffuse alias; its PLY writer can emit the common unsigned-char RGB triplet. Blender can import/export PLY colors with a chosen color space, but the tested 4.3.2 importer did not expose the diffuse-only names as a color attribute. Full PLY converters can rebuild the records. This tool instead retains every record byte, changes only three checked header tokens under explicit authority, and gives a reversible receipt. It complements UV alias tools, which address different property semantics.

See verification details（配布ZIP内: docs/verification.md）. 1,200 independent synthetic cases covered every 8-bit code in every RGB channel, 19,496 vertices, 9,748 triangles, 529,708 unchanged body bytes and 936,969 restored original bytes. There were 36 source HOLDs and 15 receipt HOLDs. Formal native reading of 24 normal candidate/reference pairs (96 reads) showed exact VTK geometry and unsigned color codes, and identical Blender geometry and LINEAR color floats between the two normal files. Maximum Blender deviation from the ideal rational uchar/255 value was 2.96855e-8. Only normal candidates and independent references are loaded by the formal native suite.

Official and primary documentation:

- [VTK 9.3 PLY reader](https://vtk.org/doc/nightly/release/9.3/html/classvtkPLYReader.html)
- [VTK 9.3 PLY writer](https://vtk.org/doc/nightly/release/9.3/html/classvtkPLYWriter.html)
- [Blender 4.3 manual, PLY and import color space](https://docs.blender.org/manual/en/4.3/files/import_export/ply.html)
- [PLY format description (author's historical specification reproduced on Paul Bourke's site)](https://www.paulbourke.net/dataformats/ply/)
- [Library of Congress format description](https://www.loc.gov/preservation/digital/formats/fdd/fdd000501.shtml)

All fixtures and code are newly authored, generated abstract triangle patches. No imported source assets. The normalizer does not require Blender, VTK or network access. Native verification requires those locally installed readers. MIT license.
