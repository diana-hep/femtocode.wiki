_Note: These are all early prototypes._

# Data as Python objects

Femtocode data would usually not be represented as Python objects, but I define a mapping here just to be concrete about what the prototype shredding/assembly algorithms do. See [Type System](Type System) for an elaboration on Femtocode types.

Femtocode schema | Python (3) type | Python example
:---|:---|:---
Null | `NoneType` | `None`
Boolean | `bool` | `True`, `False`
Number | `int`, `float` | `3`, `3.14`
String with `charset="bytes"` | `bytes` | `b"hello"`
String with `charset="unicode"` | `str` | `u"hello"`
Collection | `list` | `[1, 2, 3]`
Record | `namedtuple` | `namedtuple("rec1", ["x", "y"])(3.14, b"hello")`
Union | any of the above _(ambiguous)_ | `None`, `3.14`, `b"hello"`

# Shredding algorithm

Turns Python objects into arrays similar to the ones Femtocode kernels will operate on.

First, some preliminaries (class definitions, found in `statementlist.py`).

```python
class ColumnName(object):
    sizeSuffix = "@size"
    tagSuffix = "@tag"
    
    def __init__(self, *seq):
        self.seq = seq

    def size(self):
        return ColumnName(*(self.seq + (self.sizeSuffix,)))

    def tag(self):
        return ColumnName(*(self.seq + (self.tagSuffix,)))

    def rec(self, fieldName):
        return ColumnName(*(self.seq + (fieldName,)))

    def pos(self, position):
        return ColumnName(*(self.seq + (position,)))

    def issize(self):
        return self.endswith(ColumnName.sizeSuffix)

    def istag(self):
        return self.endswith(ColumnName.tagSuffix)

    def __eq__(self, other):
        return isinstance(other, ColumnName) and self.seq == other.seq

    def __hash__(self):
        return hash((ColumnName, self.seq))

class Column(object):
    def __init__(self, name, schema):
        self.name = name
        self.schema = schema
        
    def __repr__(self):
        return "Column({0}, {1})".format(self.name, self.schema)

    def __eq__(self, other):
        return self.name == other.name and self.schema == other.schema

class DataColumn(Column):
    def __repr__(self):
        return "DataColumn({0}, {1})".format(self.name, self.schema)
    
class RecursiveColumn(Column):
    def __repr__(self):
        return "RecursiveColumn({0}, {1})".format(self.name, self.schema)

class SizeColumn(Column):
    def __init__(self, name, depth):
        super(SizeColumn, self).__init__(name, integer(0, almost(inf)))
        self.depth = depth

    def __repr__(self):
        return "SizeColumn({0}, {1})".format(self.name, self.depth)

class TagColumn(Column):
    def __init__(self, name, possibilities):
        super(TagColumn, self).__init__(name, integer(0, len(possibilities)))
        self.possibilities = possibilities

    def __repr__(self):
        return "TagColumn({0}, {1})".format(self.name, self.possibilities)
```

Now the shredding algorithm.

```python
def shred(obj, schema, columns, name):
    if isinstance(name, string_types):
        name = ColumnName(name)

    if isinstance(columns.get(name), RecursiveColumn):
        columns[name].data.append(obj)

    elif isinstance(schema, Null):
        pass

    elif isinstance(schema, (Boolean, Number)):
        columns[name].data.append(obj)

    elif isinstance(schema, String):
        columns[name].data.extend(list(obj))

        if schema.charset != "bytes" or schema.fewest != schema.most:
            sizeName = name.size()
            columns[sizeName].data.append(len(obj))

    elif isinstance(schema, Collection):
        if schema.fewest != schema.most:
            size = len(obj)
            for n, c in columns.items():
                if n.startswith(name) and n.endswith(ColumnName.sizeSuffix):
                    c.data.append(size)

        items = schema.items
        for x in obj:
            shred(x, items, columns, name)

    elif isinstance(schema, Record):
        for n, t in schema.fields.items():
            self.assertTrue(hasattr(obj, n))
            shred(getattr(obj, n), t, columns, name.rec(n))

    elif isinstance(schema, Union):
        tag = columns[name.tag()]
        for i, p in enumerate(tag.possibilities):
            if obj in p:
                tag.data.append(i)
                shred(obj, p, columns, name.pos(i))
                break

    else:
        raise Exception("unexpected type: {0} {1}".format(type(schema), schema))
```

# Assembly algorithm

Turns Femtocode columns back into the Python representation, for closed-loop tests.

```python
def assemble(schema, columns, name):
    if isinstance(name, string_types):
        name = ColumnName(name)

    if isinstance(columns.get(name), RecursiveColumn):
        col = columns[name]
        out = col.data[col.pointer]
        col.pointer += 1
        return out

    elif isinstance(schema, Null):
        return None

    elif isinstance(schema, (Boolean, Number)):
        col = columns[name]
        out = col.data[col.pointer]
        col.pointer += 1
        return out

    elif isinstance(schema, String):
        col = columns[name]
        if schema.charset == "bytes" and schema.fewest == schema.most:
            size = schema.fewest
        else:
            sizeCol = columns[name.size()]
            size = sizeCol.data[sizeCol.pointer]
            sizeCol.pointer += 1

        if schema.charset == "bytes":
            if sys.version_info[0] >= 3:
                out = bytes(col.data[col.pointer:col.pointer + size])
            else:
                out = b"".join(col.data[col.pointer:col.pointer + size])
        else:
            out = u"".join(col.data[col.pointer:col.pointer + size])
        col.pointer += size
        return out

    elif isinstance(schema, Collection):
        if schema.fewest == schema.most:
            size = schema.fewest
        else:
            size = None
            for n, c in columns.items():
                if n.startswith(name) and n.endswith(ColumnName.sizeSuffix):
                    size = c.data[c.pointer]
                    c.pointer += 1
            self.assertIsNotNone(size)

        items = schema.items
        return [assemble(items, columns, name) for i in xrange(size)]

    elif isinstance(schema, Record):
        names = sorted(schema.fields.keys())
        return namedtuple("tmp", names)(*[assemble(schema.fields[n], columns, name.rec(n)) for n in names])

    elif isinstance(schema, Union):
        tag = columns[name.tag()]
        pos = tag.data[tag.pointer]
        tag.pointer += 1
        return assemble(tag.possibilities[pos], columns, name.pos(pos))

    else:
        raise Exception("unexpected type: {0} {1}".format(type(schema), schema))
```

