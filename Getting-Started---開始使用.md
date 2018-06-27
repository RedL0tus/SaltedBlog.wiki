To get started with SaltedBlog, there are two options:
- Use the same theme as this repo.
- Make your own theme.

If you want to use the same theme as this repo
----------------------------------------------
Just fork and edit `manifest.json` and `meta.json` and change the information inside to your own version. If you want to generate RSS feed, please run `bash scripts/generate_rss.sh` (It requires unix tools). After that, you can directly deploy it to your server just like normal static web pages.

If you want to create your own theme
------------------------------------
What SaltedBlog really do is to parse web page's manifest and use [Mustache.js](https://github.com/janl/mustache.js) to render the page. Because of this, right now all of the themes must written in the format of {{Mustaches}}, here is it's official [guide](https://github.com/janl/mustache.js#usage). SaltedBlog will feed everything from the manifest to Mustache.js with some modifications. Here is an minimum version of `manifest.json` for SaltedBlog to work.

```json
{
    "meta": "meta.json",
    "mode": "js",
    "modeSettings": {
        "index": "index.html",
        "post": "post.html",
        "redirect": true
    },
    "locale": "en-US",
    "timeParsing": true,
    "timeParsingOptions": {
        "weekday": "short",
        "year": "numeric",
        "month": "short",
        "day": "numeric"
    }
}
```
- meta: Location of posts meta, it can be any JSON file with an array called posts, more details are down below. NECESSARY
- mode: Mode of SaltedBlog, right now only one mode is supported which is `js`. NECESSARY
- modeSettings: Settings for the chosen mode.
  - index: Location of index page. NECESSARY
  - post: Location of the posts page, it can be the same file as `index`. NECESSARY
  - redirect: Redirect from `index` and `post` while `post` parameter were given to the page. OPTIONAL
- loale: Currently it will only affect for the next option. OPTIONAL
- timeParsing: Parsing date in in posts meta. OPTIONAL
- timeParsingOptions: Time Parsing options for `date` items in posts meta, right now it's in vanilla JavaScript `Date.toLocaleDateString()` [format](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/toLocaleString). OPTIONAL

You can add whatever you want and use them in the page. For example, you can add `"author": "KayMW"` to the manifest and access it in the HTML file using `{{ author }}`.

In the demo, it is also a [Web APP Manifest](https://developer.mozilla.org/en-US/docs/Web/Manifest).

For the posts meta, it have to contain an array named `posts`, here is an example:

```json
{
    "posts": [
        {
            "id": "htmldirect",
            "file": "posts/htmldirect.html",
            "type": "html",
            "title": "HTML direct output",
            "date": "2018-06-25T22:52:57+0800"
        },
        {
            "id": "welcome-to-saltedblog",
            "file": "posts/welcome-to-saltedblog.md",
            "type": "markdown",
            "title": "Welcome to SaltedBlog!",
            "date": "2018-06-25T22:52:07+0800"
        }
    ]
}
```
- id: Page id that will be used in URL to find corresponding post.
- file: Location to the post file itself.
- type: The name of the plugin SaltedBlog is going to load, it have to be in the same directory as the main JavaScript file.
- date: Date when the post is written, it have to be in the format that JavaScript can process, ISO format is recommended.

Then, link SaltedBlog's core JS file and manifest to your html:

```html
<link rel="manifest" href="manifest.json"> <!-- Manifest must linked before JS file to avoid problems -->
<script async=true data-main="js/saltedblog.min" src="https://cdnjs.cloudflare.com/ajax/libs/require.js/2.3.5/require.min.js"></script>
```

Right now SaltedBlog rely on Require.js to load dependencies. Replace the value in `data-main` to the location where you put your SaltedBlog core JS file.

Here is the minimum version of index.html for SaltedBlog to work:

```html
<!DOCTYPE html>
<html>
    <head>
        <link rel="manifest" href="manifest.json"> <!-- Manifest must linked before JS file to avoid problems -->
        <script async=true data-main="js/saltedblog.min" src="https://cdnjs.cloudflare.com/ajax/libs/require.js/2.3.5/require.min.js"></script>
    </head>
    <body>
        <ul>
        {{ #posts }}
            <li>
                <a href="{{ link }}">{{ title }}</a>
            </li>
        {{ /posts }}
        </ul>
    </body>
</html>
```

SaltedBlog will dispatch two events while loading. They are `SaltedBlogStart` and `SaltedBlogDone`. You can use them to create your own loading effects.

-----

要開始使用 SaltedBlog 的話，目前有兩種選擇：
- 使用跟 demo 一樣的主題
- 自己製作主題

如果要使用跟 demo 一樣的主題
-------------------------

直接 Fork 本 Repo，根據你自己的需要對裏面的那些 json 做修改即可。如果需要 RSS 的話請在有 Unix tools 的環境下執行 `scripts/generate_rss.sh`。然後就可以像一般的靜態網頁一樣部署到服務器上了。

如果要自己製作主題
----------------

首先要說的是，SaltedBlog 本質上是一個用 [Mustache.js](https://github.com/janl/mustache.js) 模板引擎渲染特定格式的 JSON 的小程序。它需要至少有一個 HTML 頁面和一個或一些 JSON 作爲配置文件來正常工作。
SaltedBlog 需要一個主配置文件，需要跟 [Web APP Manifest](https://developer.mozilla.org/en-US/docs/Web/Manifest) 用同樣的方式引入，所以實際上可以把它跟 Web APP Manifest 做在一起。 SaltedBlog 目前需要的格式如下：

```json
{
    "meta": "meta.json",
    "mode": "js",
    "modeSettings": {
        "index": "index.html",
        "post": "post.html",
        "redirect": true
    },
    "locale": "zh-CN",
    "timeParsing": true,
    "timeParsingOptions": {
        "weekday": "short",
        "year": "numeric",
        "month": "short",
        "day": "numeric"
    }
}
```
- meta: 指向任意一個含有 posts 數組的的 JSON，也可以是這個 JSON 本身。 **必須**
- mode: SaltedBlog 的工作模式。目前位置它還只有 `js` 一個模式。 **必須**
- modeSettings: 當前工作模式的相關配置。 **必須**
  - index: 索引頁面的位置。 **必須**
  - post: 文章頁面的位置，可以跟 index 指向同一個頁面。 **必須**
  - redirect: 是否需要在獲取到 `post` 參數後自動從 `index` 跳轉到對應 `post`。 **可選**
- locale: 本地化設置，目前位置只會影響下面的關於時間處理的部分。**可選**
- timeParsing: 是否解析 posts 數組的成員的 date 項目。 **可選**
- timeParsingOptions: 僅在上一條爲 `true` 時才有效，使用 [Date.toLocaleDateString()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/toLocaleString) 的格式。 **可選**

除了上述項目以外你還可以添加自己需要的項目，然後在 HTML 裏通過 Mustache 的語法來訪問。比如說我在這裏添加一個 `"author": "KayMW"`，就可以在 HTML 裏加入 `{{ author }}` 來訪問它。

然後就是 posts meta。實際上只要是一個含有 posts 數組的 JSON 就行了。下面是一個示例：

```json
{
    "posts": [
        {
            "id": "htmldirect",
            "file": "posts/htmldirect.html",
            "type": "html",
            "title": "HTML direct output",
            "date": "2018-06-25T22:52:57+0800"
        },
        {
            "id": "welcome-to-saltedblog",
            "file": "posts/welcome-to-saltedblog.md",
            "type": "markdown",
            "title": "Welcome to SaltedBlog!",
            "date": "2018-06-25T22:52:07+0800"
        }
    ]
}
```

- id: 頁面的標識符，在訪問的時候需要。
- file: 文章的文件所在地，需要能夠從外部訪問。
- type: 文件的類型。 SaltedBlog 會自動載入對應的“插件”。
- title: 文章的標題。
- date: 發佈時間。

再之後就是把 SaltedBlog 的核心 JS 文件鏈接到你的 HTML 裏：

```html
<link rel="manifest" href="manifest.json"> <!-- Manifest 必須放在 JS 之前 -->
<script async=true data-main="js/saltedblog.min" src="https://cdnjs.cloudflare.com/ajax/libs/require.js/2.3.5/require.min.js"></script>
```
現階段 SaltedBlog 需要使用 Require.js 來載入依賴等等。根據你放置 SaltedBlog 核心文件的位置來修改 `data-main` 裏的值。

下面是一個最小化的能使用的索引頁面：

```html
<!DOCTYPE html>
<html>
    <head>
        <link rel="manifest" href="manifest.json"> <!-- Manifest must linked before JS file to avoid problems -->
        <script async=true data-main="js/saltedblog.min" src="https://cdnjs.cloudflare.com/ajax/libs/require.js/2.3.5/require.min.js"></script>
    </head>
    <body>
        <ul>
        {{ #posts }}
            <li>
                <a href="{{ link }}">{{ title }}</a>
            </li>
        {{ /posts }}
        </ul>
    </body>
</html>
```

如果需要製作加載動畫的話，SaltedBlog 會在載入後發佈兩個事件，分別爲 `SaltedBlogStart` 和 `SaltedBlogDone`，可以根據它們判斷是否完成了渲染。