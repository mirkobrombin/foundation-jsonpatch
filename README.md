# jsonpatch

Changes JSON documents with patches, and finds the patch between two documents, for Foundation programs. It is
written in Foundation alone.

- `Apply` does what a patch after [RFC 6902](https://www.rfc-editor.org/rfc/rfc6902) says: `add`, `remove`,
  `replace`, `move`, `copy` and `test`. All of it works or nothing changes, and a `Fault` names the operation.
- `Merge` applies a merge patch after [RFC 7396](https://www.rfc-editor.org/rfc/rfc7396), which looks like the
  document itself and removes keys with null.
- `Diff` returns the patch that makes the second document of the first. A value put into the middle of a list is one
  operation. `MergeDiff` returns a merge patch, if one can say it.

Numbers stay as they were written. A document that grows past four million values by copies of itself is refused, so
patches from others are safe.

## Use

```
dependency jsonpatch ^0.1.0 registry foundation
dependency jsontree ^0.1.1 registry foundation
```

```foundation
import jsonpatch
import jsontree
import std.text

fn changed(document jsontree.Document, body String) Result<String, String> {
    const patch = jsontree.Parse(body) else reason {
        return .Err(reason)
    }
    match jsonpatch.Apply(document, patch) {
        Ok(next): .Ok(next.Text())
        Err(fault): .Err(text.Copy(fault.Reason))
    }
}
```

The tests are those of [json-patch-tests](https://github.com/json-patch/json-patch-tests), the samples of RFC 7396,
and 3000 random pairs of documents that a patch must lead from one to the other.

## License

MIT OR Apache-2.0.
