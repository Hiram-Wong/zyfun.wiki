# cms接口

了解cms接口便于开发。

## 1. 苹果cms

常见路径
1. 标准cms /api.php/provide/vod/
2. 采集站 /cjapi/mc10/vod/json.html
3. 采集站 /inc/api_mac10.php

```
分类: ?ac=class
列表: ?ac=videolist&t=${t}&pg=${pg}  不支持filter
搜索: ?wd=${wd}
详情: ?ac=detail&ids=${id}
```

## 2. drpy[js0]

```
分类: ?ac=class
列表: ?ac=videolist&t=${t}&pg=${pg}&f=${f}
搜索: ?wd=${wd}
详情: ?ac=detail&ids=${id}
```

## 3. app[v3]

常见路径
1. /api.php/app

```
分类: /nav
列表: /video?tid=${t}&pg=${pg}&${f}
搜索: /search?text=${wd}
详情: /video_detail?id=${id}
```

## 4. app[v1]

常见路径
1. /v1.vod

```
分类: /types
列表: ?tid=${t}&page=${pg}&${f}
搜索: ?wd=${wd}
详情: /detail?vod_id=${id}
```

## 5. hipy[t4]

```
分类: &extend=${ext}&filter=true
列表: ?ac=videolist&t=${t}&pg=${pg}&extend=${ext}&ext=${encodedStr}
搜索: ?wd=${wd}&extend=${ext}
详情: ?ac=detail&ids=${id}&extend=${ext}
```

## 6. catvod[nodejs]

```
分类: /home
分类: /category  post传参{id: t,page: pg,filters: f}
搜索: /search  post传参{wd: wd, pg: pg}
详情: /detail  post传参{id: id}
```