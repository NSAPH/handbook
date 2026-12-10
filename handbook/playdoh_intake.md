# Data Intake Form

The `data/play-doh/` folder in the lab share is an unstructured data repository housing datasets that do not conform to the [LEGO](lego_data_model.md) standards. This space primarily stores data that has been imported into NSAPH data folders by NSAPH members. This page describes how to fill out the [data intake form](https://docs.google.com/forms/d/e/1FAIpQLSepkUF7_huaMQ_30tsCHOXjuSU2sf9zB9WcIGgO9QRy5Pw3mQ/viewform?usp=publish-editor) to import data into NSAPH data folders.

Data can only be imported into NSAPH data folders if it is documented with metadata and, with appropriate exceptions, shared with the NSAPH research community. This supports data security and the FAIR principles (Findable, Accessible, Interoperable, Reusable). Imported data is cataloged in the Play-Doh catalog and, when applicable, stored in `data/play-doh/`.

> ⚠️ **All import requests must go through the [data intake form](https://docs.google.com/forms/d/e/1FAIpQLSepkUF7_huaMQ_30tsCHOXjuSU2sf9zB9WcIGgO9QRy5Pw3mQ/viewform?usp=publish-editor).**
>
> If you need help filling it out, please reach out to a member of the Data Team via Basecamp.

## Definitions

* **Author:** the person or organization that created the dataset. If you have transformed another dataset in any way, you are considered the author of the derived dataset.
* **Depositor:** the person requesting to import a dataset into NSAPH data folders.
* **Data Team member:** a member of the NSAPH Data Team who helps the depositor get access to the data in NSAPH project folders.
* **Publicly accessible:** the data, or the code and source data to produce it, is available on a publicly accessible website, regardless of whether it has a DOI.

## Filling out the Form
### Decision Tree

Answer the questions in the decision tree below to find your outcome. The [intake form](https://docs.google.com/forms/d/e/1FAIpQLSepkUF7_huaMQ_30tsCHOXjuSU2sf9zB9WcIGgO9QRy5Pw3mQ/viewform?usp=publish-editor) asks the same questions in the same order. Your outcome determines whether you need to create a Harvard Dataverse entry (and get a DOI), where your data will be stored, and what other NSAPH members can see in the Play-Doh catalog.

![Play-Doh data intake decision tree](imgs/playdoh_decision_tree.png)

```{raw} html
<div id="pdt-overlay-holder" class="pdt-holder"></div>
<style>
.pdt-wrap { position: relative; display: block; line-height: 0; }
.pdt-wrap > img { display: block; width: 100%; height: auto; }
.pdt-wrap > svg.pdt-svg { position: absolute; left: 0; top: 0; width: 100%; height: 100%; pointer-events: none; overflow: visible; }
.pdt-svg .pdt-node, .pdt-svg .pdt-edge, .pdt-svg .pdt-label { fill: none; stroke: #d9480f; vector-effect: non-scaling-stroke; stroke-linejoin: round; stroke-linecap: round; }
.pdt-svg .pdt-node { stroke-width: 4px; stroke-opacity: 0.5; }
.pdt-svg .pdt-edge { stroke-width: 6px; stroke-opacity: 0.3; }
.pdt-svg .pdt-label { stroke-width: 3px; stroke-opacity: 0.5; fill: #d9480f; fill-opacity: 0.05; }
.pdt-bar { display: flex; flex-wrap: wrap; align-items: center; gap: 0.4rem; margin: 0.5rem 0; line-height: 1.4; }
.pdt-bar .pdt-bar-label { font-size: 0.9em; margin-right: 0.25rem; }
.pdt-bar button { font: inherit; font-size: 0.9em; padding: 0.2rem 0.7rem; border: 2px solid #d9480f; border-radius: 4px; background: transparent; color: inherit; cursor: pointer; }
.pdt-bar button[aria-pressed="true"] { background: #d9480f; color: #fff; box-shadow: inset 0 2px 3px rgba(0,0,0,0.35); }
.pdt-bar button:focus-visible { outline: 3px solid #1c7ed6; outline-offset: 2px; }
.pdt-summary { margin: 0 0 0.75rem; padding: 0.6rem 0.9rem; border-left: 4px solid #d9480f; background: rgba(217, 72, 15, 0.06); border-radius: 0 4px 4px 0; line-height: 1.5; }
.pdt-summary[hidden] { display: none; }
.pdt-examples { display: none; }
.pdt-summary .pdt-summary-title { font-weight: 600; margin: 0 0 0.4rem; }
.pdt-summary > :last-child { margin-bottom: 0; }
</style>
<script>
(function () {
  // Pixel coordinates in the exported PNG (3690 x 2490). PNG pixel = Lucid canvas + (1050, 50);
  // export crop box: x -1050, y -50, w 3690, h 2490 (the diagram's container).
  var VIEW_W = 3690, VIEW_H = 2490;
  // Decision diamonds: bounding box [x, y, w, h]. Endpoint boxes: rect [x, y, w, h].
  var NODES = {
    Q1:       { shape: "diamond", box: [1660,   60, 770, 340] }, // Are you the author?
    A1:       { shape: "diamond", box: [ 860,  490, 370, 430] }, // Author: publicly accessible?
    A2:       { shape: "diamond", box: [  60, 1010, 370, 430] }, // Author: has a DOI?
    AP:       { shape: "diamond", box: [ 860, 1010, 370, 430] }, // Author: willing to share?
    N1:       { shape: "diamond", box: [2860,  490, 370, 430] }, // Non-author: publicly accessible?
    N2:       { shape: "diamond", box: [1660, 1010, 370, 430] }, // Non-author: has a DOI?
    NF:       { shape: "diamond", box: [2060, 1530, 370, 430] }, // Non-author: organization's public data source?
    NP:       { shape: "diamond", box: [2860, 1530, 370, 430] }, // Non-author: author gave permission?
    EDOI_A:   { shape: "rect", box: [  60, 2050, 370, 380] },    // Catalog the existing DOI (author)
    ECAFE_A:  { shape: "rect", box: [ 460, 2050, 370, 380] },    // Create a Dataverse entry
    ESHARE_A: { shape: "rect", box: [ 860, 2050, 370, 380] },    // Share if permission is granted (author)
    EHOLD_A:  { shape: "rect", box: [1260, 2050, 370, 380] },    // Hold and potentially share later on
    EDOI_N:   { shape: "rect", box: [1660, 2050, 370, 380] },    // Catalog the existing DOI (non-author)
    EFED_N:   { shape: "rect", box: [2060, 2050, 370, 380] },    // Contribute to CAFE extracted datasets
    ECAFE_N:  { shape: "rect", box: [2460, 2050, 370, 380] },    // Encourage creation of a Dataverse entry
    ESHARE_N: { shape: "rect", box: [2860, 2050, 370, 380] },    // Share if permission is granted (non-author)
    EHOLD_N:  { shape: "rect", box: [3260, 2050, 370, 380] }     // Hold until author permission
  };
  // Connectors: polyline points; label = [text, position along the line (0-1), optional dx, dy nudge
  // in PNG pixels for labels that Lucid draws beside or above the line rather than on it].
  var EDGES = {
    "Q1-yes":        { pts: [[1662,230],[1045,230],[1045,491]],             label: ["Yes", 0.33] },
    "Q1-no":         { pts: [[2428,230],[3045,230],[3045,491]],             label: ["No", 0.42, 17, -20] },
    "A1-yes":        { pts: [[861,705],[245,705],[245,1011]],               label: ["Yes", 0.5, -21, -21] },
    "A1-no":         { pts: [[1045,919],[1045,1011]],                       label: ["No", 0.5] },
    "A2-yes":        { pts: [[245,1439],[245,2049]],                        label: ["Yes", 0.5] },
    "A2-no":         { pts: [[429,1225],[861,1225]],                        label: ["No", 0.5] },
    "AP-anyone":     { pts: [[983,1371],[983,1745],[645,1745],[645,2049]],  label: ["Yes, anyone can access it", 0.83] },
    "AP-permission": { pts: [[1107,1371],[1107,2049]],                      label: ["Yes, if granted permission", 0.75] },
    "AP-no":         { pts: [[1229,1225],[1445,1225],[1445,2049]],          label: ["No", 0.84] },
    "N1-yes":        { pts: [[2861,705],[1845,705],[1845,1011]],            label: ["Yes", 0.39, -19, -21] },
    "N1-no":         { pts: [[3045,919],[3045,1531]],                       label: ["No", 0.5] },
    "N2-yes":        { pts: [[1845,1439],[1845,2049]],                      label: ["Yes", 0.5] },
    "N2-no":         { pts: [[2029,1225],[2245,1225],[2245,1531]],          label: ["No", 0.69, 26, -11] },
    "NF-yes":        { pts: [[2245,1959],[2245,2049]],                      label: ["Yes", 0.5, -32, 0] },
    "NF-no":         { pts: [[2429,1745],[2861,1745]],                      label: ["No", 0.5, 0, -21] },
    "NP-anyone":     { pts: [[2951,1853],[2645,1853],[2645,2049]],          label: ["Yes, anyone can access it", 0.89] },
    "NP-permission": { pts: [[3045,1959],[3045,2049]],                      label: ["Yes, if granted permission", 0.5] },
    "NP-no":         { pts: [[3229,1745],[3445,1745],[3445,2049]],          label: ["No", 0.86] }
  };
  // Each example lists the node and edge ids on its path, in order.
  var EXAMPLES = {
    "Example 1": ["Q1", "Q1-yes", "A1", "A1-yes", "A2", "A2-no", "AP", "AP-anyone", "ECAFE_A"],
    "Example 2": ["Q1", "Q1-no", "N1", "N1-no", "NP", "NP-permission", "ESHARE_N"],
    "Example 3": ["Q1", "Q1-no", "N1", "N1-yes", "N2", "N2-no", "NF", "NF-no", "NP", "NP-anyone", "ECAFE_N"],
    "Example 4": ["Q1", "Q1-yes", "A1", "A1-no", "AP", "AP-no", "EHOLD_A"],
    "Example 5": ["Q1", "Q1-no", "N1", "N1-no", "NP", "NP-no", "EHOLD_N"]
  };

  var SVGNS = "http://www.w3.org/2000/svg";
  function el(name, attrs) {
    var e = document.createElementNS(SVGNS, name);
    for (var k in attrs) e.setAttribute(k, attrs[k]);
    return e;
  }
  function pointAt(pts, t) {
    var lens = [], total = 0, i;
    for (i = 1; i < pts.length; i++) {
      var l = Math.hypot(pts[i][0] - pts[i - 1][0], pts[i][1] - pts[i - 1][1]);
      lens.push(l); total += l;
    }
    var d = total * t;
    for (i = 1; i < pts.length; i++) {
      if (d <= lens[i - 1] || i === pts.length - 1) {
        var f = lens[i - 1] ? Math.min(d / lens[i - 1], 1) : 0;
        return [pts[i - 1][0] + f * (pts[i][0] - pts[i - 1][0]), pts[i - 1][1] + f * (pts[i][1] - pts[i - 1][1])];
      }
      d -= lens[i - 1];
    }
    return pts[0];
  }
  function drawNode(g, n) {
    var b = n.box, pad = 6;
    if (n.shape === "diamond") {
      var cx = b[0] + b[2] / 2, cy = b[1] + b[3] / 2;
      g.appendChild(el("polygon", { "class": "pdt-node", points: [
        [cx, b[1] - pad], [b[0] + b[2] + pad, cy], [cx, b[1] + b[3] + pad], [b[0] - pad, cy]
      ].join(" ") }));
    } else {
      g.appendChild(el("rect", { "class": "pdt-node", x: b[0] - pad, y: b[1] - pad, width: b[2] + 2 * pad, height: b[3] + 2 * pad, rx: 6 }));
    }
  }
  function drawEdge(g, e) {
    g.appendChild(el("polyline", { "class": "pdt-edge", points: e.pts.join(" ") }));
    if (e.label) {
      var p = pointAt(e.pts, e.label[1]), w = e.label[0].length * 13 + 24, h = 46;
      p[0] += e.label[2] || 0; p[1] += e.label[3] || 0;
      g.appendChild(el("rect", { "class": "pdt-label", x: p[0] - w / 2, y: p[1] - h / 2, width: w, height: h, rx: 8 }));
    }
  }
  function init() {
    var holder = document.getElementById("pdt-overlay-holder");
    if (!holder || holder.getAttribute("data-ready")) return;
    var img = null, imgs = document.querySelectorAll("img");
    for (var i = 0; i < imgs.length; i++) {
      var src = imgs[i].getAttribute("src") || "";
      if (imgs[i].alt === "Play-Doh data intake decision tree" || /playdoh_decision_tree\.png$/.test(src)) { img = imgs[i]; break; }
    }
    if (!img) return;
    holder.setAttribute("data-ready", "1");
    var wrap = document.createElement("span");
    wrap.className = "pdt-wrap";
    img.parentNode.insertBefore(wrap, img);
    wrap.appendChild(img);
    var svg = el("svg", { "class": "pdt-svg", viewBox: "0 0 " + VIEW_W + " " + VIEW_H, "aria-hidden": "true", focusable: "false" });
    var g = el("g", {});
    svg.appendChild(g);
    wrap.appendChild(svg);

    var bar = document.createElement("div");
    bar.className = "pdt-bar";
    bar.setAttribute("role", "group");
    bar.setAttribute("aria-label", "Highlight an example's path on the decision tree");
    var lbl = document.createElement("span");
    lbl.className = "pdt-bar-label";
    lbl.textContent = "Highlight an example's path:";
    bar.appendChild(lbl);
    var buttons = [];
    // Summary panel below the buttons. Its content is copied from the matching
    // "Example N: ..." admonition further down the page, so each summary is written only once.
    var summary = document.createElement("div");
    summary.className = "pdt-summary";
    summary.setAttribute("aria-live", "polite");
    summary.hidden = true;
    function findAdmonition(name) {
      var titles = document.querySelectorAll(".admonition > .admonition-title");
      for (var i = 0; i < titles.length; i++) {
        if (titleText(titles[i]).indexOf(name + ":") === 0) return titles[i].parentNode;
      }
      return null;
    }
    function titleText(t) {
      var c = t.cloneNode(true);
      c.querySelectorAll("button, .toggle-button").forEach(function (x) { x.remove(); });
      return c.textContent.replace(/\s+/g, " ").trim();
    }
    function fillSummary(name) {
      while (summary.firstChild) summary.removeChild(summary.firstChild);
      var adm = name && findAdmonition(name);
      if (!adm) { summary.hidden = true; return; }
      var h = document.createElement("p");
      h.className = "pdt-summary-title";
      h.textContent = titleText(adm.querySelector(".admonition-title"));
      summary.appendChild(h);
      Array.prototype.forEach.call(adm.children, function (child) {
        if (child.classList.contains("admonition-title") || child.tagName === "BUTTON") return;
        var c = child.cloneNode(true);
        c.classList.remove("toggle-hidden");
        c.style.removeProperty("display");
        c.removeAttribute("hidden");
        summary.appendChild(c);
      });
      summary.hidden = false;
    }
    function show(name) {
      while (g.firstChild) g.removeChild(g.firstChild);
      (EXAMPLES[name] || []).forEach(function (id) {
        if (NODES[id]) drawNode(g, NODES[id]);
        else if (EDGES[id]) drawEdge(g, EDGES[id]);
      });
      buttons.forEach(function (b) { b.setAttribute("aria-pressed", b.getAttribute("data-example") === name ? "true" : "false"); });
      fillSummary(name);
    }
    Object.keys(EXAMPLES).forEach(function (name) {
      var b = document.createElement("button");
      b.type = "button";
      b.textContent = name;
      b.setAttribute("data-example", name);
      b.setAttribute("aria-pressed", "false");
      b.addEventListener("click", function () { show(b.getAttribute("aria-pressed") === "true" ? null : name); });
      buttons.push(b);
      bar.appendChild(b);
    });
    var clear = document.createElement("button");
    clear.type = "button";
    clear.textContent = "Clear";
    clear.addEventListener("click", function () { show(null); });
    bar.appendChild(clear);
    // Block-level ancestor of the image (Sphinx puts Markdown images inside a <p>).
    var block = wrap.parentNode && wrap.parentNode.tagName === "P" ? wrap.parentNode : wrap;
    block.parentNode.insertBefore(bar, block);
    block.parentNode.insertBefore(summary, block);
  }
  if (document.readyState === "loading") document.addEventListener("DOMContentLoaded", init);
  else init();
})();
</script>
```

<!-- Example summaries: hidden on the web page and shown in the panel under the decision tree buttons when an example is clicked. Each title must start with "Example N:" to match its button. -->
`````{container} pdt-examples

````{admonition} Example 1: Residential air conditioning prevalence aggregated to ZCTAs
:class: tip dropdown
A researcher aggregated a public residential air conditioning prevalence dataset to the ZIP Code Tabulation Area (ZCTA) level. The code and source data used to produce the ZCTA-level dataset are public, but the derived dataset does not have a DOI yet. The researcher is happy for anyone to use it.

```text
Are you the author? → Yes (the ZCTA aggregation makes them the author of the derived dataset)
Is the data publicly accessible? → Yes (the code and source data are public)
Does it have a DOI? → No
Are you willing to share it with the group? → Yes, anyone
```

**Outcome: Create a Dataverse entry.** The researcher creates an entry in the NSAPH subcollection of the CAFE Dataverse, submits the draft to get a DOI, and enters the DOI in the intake form. The data is stored in `data/play-doh/`, and its metadata and location are visible to the group in the Play-Doh catalog.
````

````{admonition} Example 2: A dataset shared under a data use agreement
:class: tip dropdown
A researcher wants to import a dataset they did not create. It is covered by a data use agreement (DUA), so other people can use it only if they are granted the appropriate permission.

```text
Are you the author? → No
Is the data publicly accessible? → No (it is under a DUA)
Has the author given permission to share it? → Yes, with permission
```

**Outcome: Share if permission is granted.** The data stays in the researcher's project folder. In the intake form, the researcher gives the folder's path under `research_projects/`, confirms that the Data Team has write access to it, and describes how others can request access. The dataset's basic metadata is visible to the group in the Play-Doh catalog, but its location is kept private and shared with each person once their permission is granted.
````

````{admonition} Example 3: A wildfire PM2.5 dataset the author will share with the group, but not on Harvard Dataverse
:class: tip dropdown
A researcher wants to import a wildfire PM2.5 dataset they did not create. The data is publicly available, but it does not have a DOI and was not downloaded from an organization's public data source. The author is happy for anyone in the group to use it, but does not want it posted on Harvard Dataverse.

```text
Are you the author? → No
Is the data publicly accessible? → Yes
Does it have a DOI? → No
Was it downloaded from an organization's public data source? → No
Has the author given permission to share it with the group? → Yes, anyone can access it
```

**Outcome: Encourage creation of a Dataverse entry.** Because the researcher is not the author, a Dataverse entry is encouraged but not required. Since the author does not want one, the researcher skips it and enters N/A for the DOI in the intake form. The data is stored in `data/play-doh/`, and its metadata and location are visible to the group in the Play-Doh catalog.
````

````{admonition} Example 4: A dataset that is still under development
:class: tip dropdown
A researcher created a dataset that is still under development and contains restricted data, so it cannot be shared with the group yet.

```text
Are you the author? → Yes
Is the data publicly accessible? → No
Are you willing to share it with the group? → No
```

**Outcome: Hold and potentially share later on.** The data stays in the researcher's project folder. In the intake form, the researcher gives the folder's path under `research_projects/` and confirms that the Data Team has write access to it. The dataset is not visible to the group in the Play-Doh catalog. If the researcher later decides to share it, they create a Dataverse entry and contact the Data Team to move the data into `data/play-doh/`.
````

````{admonition} Example 5: Unpublished PM2.5 component data for updated years
:class: tip dropdown
A researcher received PM2.5 component data for updated years from a collaborator at another institution. The updated years have not been published yet, so the data is not publicly available, and the collaborator has not yet agreed to it being shared with others in the group.

```text
Are you the author? → No
Is the data publicly accessible? → No
Has the author given permission to share it with the group? → No
```

**Outcome: Hold until author permission.** The data stays in the researcher's project folder. In the intake form, the researcher gives the folder's path under `research_projects/` and confirms that the Data Team has write access to it. The dataset is not visible to the group in the Play-Doh catalog. Once the collaborator agrees to share it, the researcher creates a Dataverse entry and contacts the Data Team to move the data into `data/play-doh/`.
````
`````

## Data Import Steps

**Step 1** Follow the decision tree above to find the outcome that applies to your dataset.

**Step 2** If the decision tree indicates that you should create a [Harvard Dataverse](https://dataverse.harvard.edu) entry (or encourages you to and you choose to), create it in the NSAPH subcollection of the [CAFE Dataverse](https://dataverse.harvard.edu/dataverse/cafe) following the [CAFE data management guidelines](https://climate-cafe.github.io/intro.html). If it indicates that you should contribute to CAFE extracted datasets, create an entry in the [CAFE Extracted Data Contributions](https://dataverse.harvard.edu/dataverse.xhtml?alias=cafe-extracted-data) collection instead. Extracted datasets are reposted exactly as downloaded, with the source's creator as the author and you as the depositor.

If the decision tree keeps your data in your project folder, the [intake form](https://docs.google.com/forms/d/e/1FAIpQLSepkUF7_huaMQ_30tsCHOXjuSU2sf9zB9WcIGgO9QRy5Pw3mQ/viewform?usp=publish-editor) will ask for the folder's path under `research_projects/`. Before submitting the form, grant the Data Team write access to that directory, or ask the Data Team for help.

NOTE: Submitting your Dataverse draft for publication gives you a DOI, which you enter in the [intake form](https://docs.google.com/forms/d/e/1FAIpQLSepkUF7_huaMQ_30tsCHOXjuSU2sf9zB9WcIGgO9QRy5Pw3mQ/viewform?usp=publish-editor). The CAFE team then reviews the submission (typically 1–2 weeks). You don't need to wait for CAFE approval to complete the intake form, but you do need to submit the draft and obtain the DOI first.

**Step 3** Using Globus, create a subfolder named with your username (for example, `jharvard`) within the `/import/` directory and transfer the data that needs to be imported into this folder. See the Globus user guide at ReD Sharepoint site > Documents > ReD-File Transfers with Globus.

NOTE: If you are using Globus for the first time, please notify either [Shreya Nalluri](mailto:snalluri@hsph.harvard.edu) and/or [Mahima Kaur](mailto:mahimakaur@hsph.harvard.edu) with your Globus ID so you can be added to the NSAPH collection.

**Step 4** Once the data transfer is complete, fill out and submit the [data intake form](https://docs.google.com/forms/d/e/1FAIpQLSepkUF7_huaMQ_30tsCHOXjuSU2sf9zB9WcIGgO9QRy5Pw3mQ/viewform?usp=publish-editor) so the data team can proceed with the importation process. Besides the decision tree questions, the form asks for your contact details, your PI, your institutional affiliation, and a link to your Basecamp project card; metadata describing the dataset (title, summary, DOI or N/A, spatial and temporal coverage and resolution, domain, keywords, an optional code repository, and the motivation, funding, and people involved); and the import path where you staged the data in Globus. If the decision tree keeps your data in your project folder, it also asks for the folder's path, confirmation that the Data Team has write access, and, if others can access the data with permission, how to request access.

>**What Happens After Submission?**
>The data team will:
>* Review the Dataverse entry (if applicable) and associated metadata, and confirm that the dataset meets applicable data standards and Play-Doh requirements.
>* Move the data to its final location: the `data/play-doh/` directory, or your project folder if the decision tree keeps the data there.
>* Add the dataset to the [Play-Doh catalog](https://docs.google.com/spreadsheets/d/1IPhl_-Zgn6EkWPpUkARkzNNW82RZDArxXJ98XPpm4JQ/edit?resourcekey=&gid=615500760#gid=615500760) with the visibility set by your decision tree outcome and update the data location in the intake form accordingly.
>* Get back to you with an update on the status of your import.