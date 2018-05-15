# model
モデル定義は2種類の方法で行うことができます。

## classを利用する方法
- 以下のようなmodel classを定義することで、複雑なmodelを定義できます。
- descriptionが必要な場合はこの方法を利用してください。（dicg風の記法でも実現できるかは未確認です）

### 基本パターン
```python
class ItemDetail:
    item_color = str
    item_type = str
    item_height = float
    item_width = float
    related_items = [int]

class ItemModel:
    item_id = int
    item_name = str
    item_detail = ItemDetail
```

### 詳細パターン
- doc field classを利用することでdescriptionなども記載できます。
```python
class ItemDetail:
    item_color = doc.String(description="item color")
    item_type = doc.String(description="item type such as 'car', 'bycicle', or 'bike'.")
    item_height = doc.Float(description="item height by millimeter")
    item_width = doc.Float(description="item width by millimeter")
    related_items = doc.List(int, description="related item ids")

class ItemModel:
    item_id = doc.Integer(description="item unique id")
    item_name = doc.String("item name")
    item_detail = doc.Object(ItemDetail, description="item detail class")
```
利用可能なdoc field classは以下
- 各classは共通要素として以下の4フィールドを持つ
  - name: フィールド名。指定しない場合は左辺の変数名となる。
  - description: フィールドの詳細説明。
  - required: 必須項目の場合はTrue。デフォルトはFalse。
  - choices: 複数候補のいずれかから選択して使う場合はここにリストを渡す。 
それ以外の要素についてのみ以下に個別に記載する。
- Integer
  - type: integer
  - format: int64
- Float
  - type: number
  - format: double
- String
  - type: string
- Boolean
  - type: boolean
- Tuple
  - （未実装の空クラス）
- Date
  - type: string
  - format: date
- DateTime
  - type string
  - format: date-time
- Dictionary(fields=None)
  - type: object
  - properties: fields(python dict)
- List(items=None)
  - type: array
  - items: items(python list)
- Object(cls, object_name=None)
  - type: object
  - object_name(or cls.__name__): #/definitions/{}

## dictっぽい書き方（これなんて言うんですかね？）
　modelを利用する部分で、model classを渡す代わりにその場でdict風の記載をすることも可能
```python
@doc.consumes(ItemDetail, ...)
```
の代わりに、
```python
@doc.consumes({"item_color": str, "item_type": str, ...}, ...)
```
と書けるということ。doc.String()とか多分使えない（未確認）のであんまりおすすめしないが、簡単に書くならこっちでも可。