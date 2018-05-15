# docデコレータ
- 基本的にはこのデコレータを利用してドキュメントを記載していきます。
- 予め`from sanic_openapi import doc`することで利用できます。

## route(deprecated)
複数のdocデコレータをまとめて記載することができますが、その分応用が効かないのであまり利用はおすすめしません。
### definition
```python
@doc.route(
    summary=None,
    description=None,
    consumes=None,
    produces=None,
    consumes_content_type=None,
    produces_content_type=None,
    response=None,
    exclude=None,
    path_params=None
)
```

## summary
- メソッドの要約を記載します。
- UI上で当該メソッドが折りたたまれている際の見出しにも表示されるため、詳細な説明ではなく要約を記載することを推奨します。
### definition
```python
@doc.summary(text)
```
### example
```python
@doc.summary("メソッドの要約です")
def get(request):
    ...
```

## descritpion
- メソッドの詳細な説明を記載します。
- UI上で当該メソッドが折りたたまれている際には表示されないため、要約ではなく詳細な説明を記載することを推奨します。
### definition
```python
@doc.description(text)
```
### example
```python
@doc.description("メソッドの説明です。このメソッドは○○な場合に利用します。ただし△△な場合は・・・")
def get(request):
    ...
```

## consumes
- メソッドが利用するオブジェクトを記載します。
- 主にrequest header, request body, path queryなどを経由して受け渡すものを想定します。
- path parameterは少々特殊なため、別に実装しています。ここには記載しないでください。
- 複数記載する場合は複数のdoc.consumesデコレータを併記することができます。
- mode引数にはmodelクラスもしくはmodelオブジェクトを渡します。

### definition
```python
@doc.consumes(
    model,
    description=None,
    content_type=None,
    location="query(|body|header)"
    required=False
)
```
### example
```python
@doc.consumes(ItemModel, description='item model', content_type="application/json", location='body', required=True)
@doc.consumes({"query": str}, location='query', required=True)
@doc.consumes({"limit": int}, location='query', required=False)
def get(request):
    ...
```

## produces（ゆるくdeprecated）
- result status codeが200となる場合に返すオブジェクトとその説明を記載することができる
- responseデコレータで200の場合を記載することで代替可能であり、個人的にはそうすることをおすすめする
### definition
```python
@doc.produces(
    model,
    description=None,
    content_type=None
)
```
### example
```python
@doc.produces(ItemModel, description="return item you want to get", content_type="application/json")
def get(request):
    ...
```

## exclude
- ?（詳細未調査）

## path
- path parameterの説明を記載することができる
- https://hoge.com/api/cars/<car_id: int>みたいなやつのcar_id部分
### definition
```python
@doc.path(
    name,
    description=None
)
```
### example
```python
# "/hoge/<item_id:int>"のような場合
@doc.path("item_id", "item id you want to get")
def get(request, item_id: int):
    ...
```

## responses
- ステータスコードと返却値のペアを定義することができる
- producesデコレータを利用すると200の場合についてはそちらで記載することが可能
  - 統一性の観点からはproducesを利用せず、responsesを利用して200の場合も明示的に記載するのが個人的にはおすすめ。
    - ただし本家のsanic-openapiではまだ未実装機能（次期バージョンのPRには含まれている）のため、あえて推奨はしません。
### definition
```python
@doc.responses(
    status_code,
    model,
    description=None,
    override_default=False
)
```
### example
```python
@doc.responses(200, ItemModel, description="item you want to get.")
@doc.responses(400, {"message": str}, description="request json may be invalid.")
@doc.responses(404, {"message": str}, description="no resource found on database.")
def get(request):
    ...
```
- 成功時のresult codeのデフォルトは200であるため、200以外を成功時に返したい場合はoverride_default=Trueを指定する
```python
@doc.response(201, {"result": str}, description="requested resource was created on database", override_default=True)
def put(request):
    ...
```
## tag
- メソッドにタグを付与することができる。
- 付与されたタグが同一のものはグルーピングされ、UI上でも同じグループとしてまとめて表示される。
### definition
```python
@doc.tag(name)
```
### example
```python
@doc.tag("Classify")
def get(request):
    ...
```
