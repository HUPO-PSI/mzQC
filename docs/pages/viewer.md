---
title: "Viewer"
layout: default
permalink: "/viewer/"
---
{% comment %}
viewer/mzqc-viewer.html is the single-file viewer attached to each pymzqc release. To update it:
curl -L -o docs/viewer/mzqc-viewer.html https://github.com/MS-Quality-Hub/pymzqc/releases/latest/download/mzqc-viewer.html
{% endcomment %}
{% assign viewer = site.baseurl | append: "/viewer/mzqc-viewer.html" %}
{% assign examples = "https://raw.githubusercontent.com/HUPO-PSI/mzQC/main/specification_documents/examples" %}
{% assign showcase = "https://raw.githubusercontent.com/MS-Quality-Hub/pymzqc/v1.1.0/mzqcaccessories/viewer/tests/fixtures/showcase.mzQC" %}

# mzQC Viewer

Open an mzQC file to see its content, highlighted and foldable, next to a rendered report with
tables and plots. Files are read by your browser only; nothing is uploaded.
The viewer is part of [pymzqc](https://pymzqc.readthedocs.io/en/v1.1.0/viewer.html);
[download it](https://github.com/MS-Quality-Hub/pymzqc/releases/latest/download/mzqc-viewer.html)
as a single file to use it offline.

[Open the viewer in a new tab]({{ viewer }}){:target="_blank"} ·
try an example:
[showcase]({{ viewer }}?url={{ showcase }}){:target="_blank"},
[intro run]({{ viewer }}?url={{ examples }}/intro_run.mzQC){:target="_blank"},
[QC2 longitudinal]({{ viewer }}?url={{ examples }}/example_qc2_longitudinal.mzQC){:target="_blank"},
[batch correction]({{ viewer }}?url={{ examples }}/example_batch_correction.mzQC){:target="_blank"}

<div class="mzqc-viewer-embed">
  <iframe src="{{ viewer }}?url={{ showcase }}" title="mzQC Viewer"></iframe>
</div>

<style>
  /* The site's text column is 800px; give the embedded viewer the window width
     so it can show source and report side by side. */
  .mzqc-viewer-embed { width: 96vw; position: relative; left: 50%; transform: translateX(-50%); }
  .mzqc-viewer-embed iframe { width: 100%; height: 80vh; border: 1px solid #ddd; border-radius: 6px; }
</style>
