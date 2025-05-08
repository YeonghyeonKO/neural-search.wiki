### Description
Add the recursive character chunker algorithm to TextChunking processors. It is designed for processing generic text, facilitating the division of larget text bodies into smaller, semantically meaningful chunks. With `separators` and `chunk_size` parameters, the algorithm attempts to split the text using these characters in sequential order until the resulting chunks satisfy the given size requirements.

The default list of separators used by the algorithm is:
- "\n\n": preserves paragraphs.
- "\n": preserves sentences when paragraphs are not feasible to keep intact.
- " ": keeps words together when sentences must be split.
- "": simply splits by character, ensuring the text is split even if no other delimiters are appropriate.

```
PUT _ingest/pipeline/text-chunking-ingest-pipeline
{
  "description": "A text chunking ingest pipeline using recursive character chunker",
  "processors": [
    {
      "text_chunking": {
        "algorithm": {
          "recursive_character": {
            "chunk_size": 50,
            "separators": ["\n\n", "\n", " ", ""]
            "overlap_rate": 0.2
          }
        },
        "field_map": {
          "passage_text": "passage_chunk"
        }
      }
    }
  ]
}
```

### Related Issues
Resolves #1261 ([PROPOSAL] RecursiveCharacterTextSplitter as a new algorithm of Text Chunking Processor)
<!-- List any other related issues here -->

### Check List
- [x] New functionality includes testing.
- [ ] New functionality has been documented.
- [ ] API changes companion pull request [created](https://github.com/opensearch-project/opensearch-api-specification/blob/main/DEVELOPER_GUIDE.md).
- [x] Commits are signed per the DCO using `--signoff`.
- [ ] Public documentation issue/PR [created](https://github.com/opensearch-project/documentation-website/issues/new/choose).

By submitting this pull request, I confirm that my contribution is made under the terms of the Apache 2.0 license.
For more information on following Developer Certificate of Origin and signing off your commits, please check [here](https://github.com/opensearch-project/neural-search/blob/main/CONTRIBUTING.md#developer-certificate-of-origin).
