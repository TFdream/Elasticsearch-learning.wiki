
## 1.索引
### 索引配置
```
PUT http: //10.10.30.195:9200/users
{
    "settings" : {
        "index" : {
            "number_of_shards" : 3, 
            "number_of_replicas" : 2 
        }
    }
}
```

### 2.创建索引
Mappings设置如下：
```
PUT http: //10.10.30.195:9200/users
{
    "settings" : {
        "number_of_shards" : 3,
        "number_of_replicas" : 2 
    },
    "mappings": {
        "_doc": {
            "properties": {
                "user_id": {
                    "type": "long"
                },
                "real_name": {
                    "type": "text"
                },
                "mobile": {
                    "type": "text"
                },
                "tags": {
                    "type": "nested",
                    "properties": {
                        "id": {
                            "type": "long"
                        },
                        "tag_id": {
                            "type": "integer"
                        },
                        "tag_type": {
                            "type": "integer"
                        },
                        "tag_value": {
                            "type": "text"
                        },
                        "operator_id": {
                            "type": "integer"
                        },
                        "create_time": {
                            "type": "date",
                            "format": "strict_date_optional_time||epoch_millis"
                        },
                        "update_time": {
                            "type": "date",
                            "format": "strict_date_optional_time||epoch_millis"
                        }
                    }
                },
                "operator_id": {
                    "type": "integer"
                },
                "update_time": {
                    "type": "date",
                    "format": "strict_date_optional_time||epoch_millis"
                }
            }
        }
    }
}
```

### 查看索引Mapping
```
GET http://10.10.30.195:9200/users
```

### 查看Mappings
```
GET http://10.10.30.195:9200/users/_mapping
```

### 查看Settings
```
GET http://10.10.30.195:9200/users/_settings
```

## 2.文档
### 1.创建
方式1:put
```
PUT twitter/_doc/1
{
    "user" : "kimchy",
    "post_date" : "2009-11-15T14:12:12",
    "message" : "trying out Elasticsearch"
}
```

方式2:create
```
PUT twitter/_doc/1/_create
{
    "user" : "kimchy",
    "post_date" : "2009-11-15T14:12:12",
    "message" : "trying out Elasticsearch"
}
```

方式3: 自动生成ID
```
POST twitter/_doc/
{
    "user" : "kimchy",
    "post_date" : "2009-11-15T14:12:12",
    "message" : "trying out Elasticsearch"
}
```

### 2.Update
```
POST test/_doc/1/_update
{
    "doc" : {
        "name" : "new_name"
    }
}
```

### 3.Delete
```
DELETE /twitter/_doc/1
```

### 4.
```
POST _reindex
{
  "source": {
    "index": "twitter"
  },
  "dest": {
    "index": "new_twitter"
  }
}
```

## 分词
### 分词
```
POST /_analyze
{
"analyzer":"standard",
"text":["iPhone 11 PRO"]
}
```

## 搜索案例
### 1.搜索满足条件的标签
```
{
    "query": {
        "bool": {
            "must": [
                {
                    "match": {
                        "user_id": 11
                    }
                }, 
                {
                    "match": {
                        "real_name": "张三"
                    }
                }, 
                {
                    "match": {
                        "mobile": "18611506666"
                    }
                }, 
                {
                    "nested": {
                        "path": "tags", 
                        "query": {
                            "bool": {
                                "must": [
                                    {
                                        "match": {
                                            "tags.tag_id": 8
                                        }
                                    }, 
                                    {
                                        "match": {
                                            "tags.tag_name": "婚姻状况"
                                        }
                                    }
                                ]
                            }
                        }
                    }
                }, 
                {
                    "range": {
                        "update_time": {
                            "gte": "2019-09-03T00:00:00", 
                            "lte": "2019-09-30T23:59:59", 
                            "format": "yyyy-MM-dd'T'HH:mm:ss"
                        }
                    }
                }
            ]
        }
    }, 
    "sort": [
        {
            "update_time": {
                "order": "desc"
            }
        }
    ], 
    "size": 20, 
    "from": 0
}
```

### 2.同一个字段，多个值搜索
```
{"query": {
            "bool":
                {
                "must": [
                            {"bool": {"should":[{"match_phrase": {"pdf_title":"年度报告"}},{"match_phrase":{"pdf_title":"季度报告"}}]}},
                            {"range": {"announce_date": {"gte": "2017-01-01","lte": "2018-12-31"}}},
                            {"terms": {"html_status": ["201", "300", "301", "302"]}},
                            {"terms": {"trade_code.keyword": ["600548","000548"]}}],
               "must_not": [{"wildcard": {"origin_title.keyword": '*摘要'}},{"wildcard": {"origin_title.keyword": '*年度报告书'}}],
               }},
        "sort": [{"announce_date": "asc"}]
        }
```

查找值包含某些文本的情况：
* 完全匹配情况下，对同一个字段的多个值搜索，使用terms查询,举例：
{"terms": {"html_status": ["201", "300", "301", "302"]}}
* 如果不完全匹配，则在must里添加bool查询，再在bool里添加should查询,举例：
{"bool": {"should":[{"match_phrase": {"pdf_title":"年度报告"}},{"match_phrase":{"pdf_title":"季度报告"}}]}}

## 相关链接
* [Document APIs](https://www.elastic.co/guide/en/elasticsearch/reference/6.2/docs.html)
* [用match_phrase解决match和term查询不能精确匹配的问题](https://blog.csdn.net/camelcanoe/article/details/79544155)