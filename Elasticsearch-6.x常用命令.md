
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

## 相关链接
* [Document APIs](https://www.elastic.co/guide/en/elasticsearch/reference/6.2/docs.html)