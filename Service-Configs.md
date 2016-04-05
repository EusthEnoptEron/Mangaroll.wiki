## mangareader.net

```json
{
    "name": "Mangareader (dynamic)",
    "dynamic": {
        "url": "http://www.mangareader.net/popular",
        "type": "container",
        "itemSelector": ".mangaresultitem",
        "nameSelector": ".manga_name h3",
        "linkSelector": ".manga_name h3 a",
        "thumbSelector": ".imgsearchresults",
        "nextPageSelector": "#sp strong + a",
        "handler": {
            "type": "container",
            "itemSelector": "#listing tr",
            "linkSelector": "a",
            "nameSelector": "a",
            "handler": {
                "type": "manga",
                "itemSelector": "#imgholder img",
                "nextPageSelector": "#navi .next a"
            }
        }
    }
}
```

## 4chan.org

```json
{
    "name": "/c/",
    "dynamic": {
        "url": "http://boards.4chan.org/c/",
        "type": "container",
        "itemSelector": ".thread .opContainer",
        "nameSelector": ".subject",
        "linkSelector": ".replylink",
        "thumbSelector": ".fileThumb img",
        "nextPageSelector": ".pages strong + a",
        "handler": {
            "type": "manga",
            "itemSelector": ".fileThumb"
        }
    }
}
```

## safebooru.org

```json
{
    "name": "Safebooru",
    "dynamic": {
        "url": "http://safebooru.org/index.php?page=tags&s=list",
        "type": "container",
        "itemSelector": ".highlightable tr",
        "nameSelector": ".tag-type-general",
        "linkSelector": ".tag-type-general a",
        "nextPageSelector": ".pagination b + a",
        "handler": {
            "type": "manga",
            "itemSelector": ".thumb a",
            "nextPageSelector": ".pagination b + a",
            "fetchSize": 2,
            "handler": {
                "itemSelector": "#image"
            }
        }
    }
}
```

## yande.re

```json
{
    "name": "Yandere",
    "dynamic": {
        "url": "https://yande.re/tag?order=count",
        "type": "container",
        "itemSelector": ".highlightable tr",
        "nameSelector": "a+a",
        "linkSelector": "a+a",
        "nextPageSelector": ".pagination .current + a",
        "handler": {
            "type": "manga",
            "itemSelector": "a.thumb",
            "nextPageSelector": ".pagination .current + a",
            "fetchSize": 1,
            "handler": {
                "itemSelector": "#image"
            }
        }
    }
}
```