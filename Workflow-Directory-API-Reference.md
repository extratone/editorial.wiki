# Editorial Workflows API
Updated `11062022-043114`

- [**Source**](http://editorial-app.appspot.com/workflows/api)
- [**Gist**](https://gist.github.com/e425af6a121475a7db51dc86c1da9e7a)
- [Drafts](drafts://open?uuid=CAABBB06-186C-437D-BC30-65844BDBEC2B)
- [WTF](https://davidblue.wtf/drafts/CAABBB06-186C-437D-BC30-65844BDBEC2B.html)
- [Local](shareddocuments:///private/var/mobile/Library/Mobile%20Documents/com~apple~CloudDocs/Written/E49796CD-1F35-42A7-AF75-B48FB72E760C.md)
- [Ulysses](ulysses://x-callback-url/open?id=uYTSF64vE5tKsRW4MjdZ_A)
- [Simplenote Local](simplenote://note/2956cfabc79e4ce18ec430a23687607b)
- [Simplenote Publish](http://simp.ly/publish/Px2FSv)
- [Things](things:///show?id=KccJvLPQDEJpozuMuGwRPR)

---

<script src="https://gist.github.com/e425af6a121475a7db51dc86c1da9e7a.js"></script>

---

# Editorial Workflows API

The workflow directory has a simple, [JSON](http://en.wikipedia.org/wiki/JSON) -based API that allows you to get information about shared workflows programmatically, for example using a Python script.

**Example:**

`http://editorial-app.appspot.com/workflows/search?format=json&q=evernote`

Returns a dictionary with a single "workflows" key that contains the search results. Each search result is a dictionary with the following keys:

* *"title"* – the workflow's title
* *"url"* – the URL of the workflow's preview page (append "?format=json" to the URL to get information about the workflow in JSON format)
* *"description"* – the plain-text description of the workflow

**Example:**

`http://editorial-app.appspot.com/workflows/recent?format=json&limit=1000`

Returns a dictionary with a single "workflows" key that contains an array of the most-recently added workflows in the directory. The optional "limit" parameter can be used to set the maximum number of workflows that should be returned (capped at 1000, defaults to 100).

Each entry in the "workflows" array is a dictionary with the following keys:

* *"title"* – the workflow's title
* *"url"* – the URL of the workflow's preview page. Append "?format=json" to the URL to get information about the workflow in JSON format.
* *"description"* – the plain-text description of the workflow
* *"install_url"* – a special editorial:// URL that can be used to add this workflow on a device that has Editorial installed. This will typically be quite long, because the URL itself contains all the workflow's data.
* *"workflow_data"* – the JSON-formatted data of the workflow, as it is stored in the workflow (.wkflw) file on the device. The exact format of this data is not documented, and may change between versions.

**Example:**

`http://editorial-app.appspot.com/workflow/5642556234792960/vJn-7Jsqklo?format=json`

Returns information about a specific workflow. The workflow can be public or unlisted (if you know the URL).

The workflow information is returned as a dictionary with the following keys:

* *"title"* – the workflow's title
* *"url"* – the URL of the workflow's preview page. Append "?format=json" to the URL to get information about the workflow in JSON format.
* *"description"* – the plain-text description of the workflow
* *"install_url"* – a special editorial:// URL that can be used to add this workflow on a device that has Editorial installed. This will typically be quite long, because the URL itself contains all the workflow's data.
* *"workflow_data"* – the JSON-formatted data of the workflow, as it is stored in the workflow (.wkflw) file on the device. The exact format of this data is not documented, and may change between versions.