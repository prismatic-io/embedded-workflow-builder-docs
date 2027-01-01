---
title: Change Data Format Connector
sidebar_label: Change Data Format
description: Convert data between JSON, XML, YAML, CSV, and JavaScript objects, and serialize JSON Lines and URL-encoded form data.
---

![Change Data Format](./assets/change-data-format.png#connector-icon)
Convert data between JSON, XML, YAML, CSV, and JavaScript objects, and serialize JSON Lines and URL-encoded form data.

## Actions

### Convert To Boolean {#converttoboolean}

Convert a value to a boolean

| Input                                  | Comments                                                                                                                                                      | Default |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| The value to be converted to a boolean | The value to convert. "true", "t", "yes" and "y" (any case) become true; "false", "f", "no" and "n" become false; any other value is converted by truthiness. |         |

### Convert To Integer {#converttoint}

Convert a value to an int

| Input                                  | Comments                                                                                                               | Default |
| -------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ------- |
| The value to be converted to a integer | The value to convert. Decimals are truncated, not rounded, and text that does not start with a number causes an error. |         |

### Convert To Number {#converttonumber}

Convert a value to a number

| Input                                 | Comments                                                                                   | Default |
| ------------------------------------- | ------------------------------------------------------------------------------------------ | ------- |
| The value to be converted to a number | The value to convert. Empty values return 0, and text that is not numeric causes an error. |         |

### Convert To String {#converttostring}

Convert a value to a string

| Input                                 | Comments                                                                                                          | Default |
| ------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ------- |
| The value to be converted to a string | The value to convert. null and undefined become an empty string; other values are converted to their string form. |         |

### CSV to JSON {#csvtojson}

Convert CSV to JSON

| Input               | Comments                                                                                                                                                                                                       | Default |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Data                | CSV data to convert to JSON                                                                                                                                                                                    |         |
| Un-Flatten CSV Keys | When enabled, keys with double-underscores will be parsed as nested objects. For example, 'person__first,person__last' will become '{ person: { first, last } }' rather than '{ person__first, person__last }' | false   |
| CSV Header          | When true, the first row is treated as a header row and each subsequent row is returned as an object keyed by those column names. When false, each row is returned as an array of values.                      | true    |

### CSV to XML {#csvtoxml}

Convert CSV to XML

| Input               | Comments                                                                                                                                                                                                       | Default |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Data                | CSV data to convert to XML                                                                                                                                                                                     |         |
| Un-Flatten CSV Keys | When enabled, keys with double-underscores will be parsed as nested objects. For example, 'person__first,person__last' will become '{ person: { first, last } }' rather than '{ person__first, person__last }' | false   |
| CSV Header          | When true, the first row is treated as a header row and each subsequent row is returned as an object keyed by those column names. When false, each row is returned as an array of values.                      | true    |

### CSV to YAML {#csvtoyaml}

Convert CSV to YAML

| Input               | Comments                                                                                                                                                                                                       | Default |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Data                | CSV data to convert to YAML                                                                                                                                                                                    |         |
| Un-Flatten CSV Keys | When enabled, keys with double-underscores will be parsed as nested objects. For example, 'person__first,person__last' will become '{ person: { first, last } }' rather than '{ person__first, person__last }' | false   |
| CSV Header          | When true, the first row is treated as a header row and each subsequent row is returned as an object keyed by those column names. When false, each row is returned as an array of values.                      | true    |

### Deserialize Binary {#deserializefrombinary}

Deserialize Binary data

| Input | Comments                                                                 | Default |
| ----- | ------------------------------------------------------------------------ | ------- |
| Data  | Binary text to deserialize so it can be referenced in a subsequent step. |         |

### Deserialize CSV {#deserializefromcsv}

Deserialize CSV data

| Input               | Comments                                                                                                                                                                                                       | Default |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Data                | CSV text to deserialize so it can be referenced in a subsequent step.                                                                                                                                          |         |
| Un-Flatten CSV Keys | When enabled, keys with double-underscores will be parsed as nested objects. For example, 'person__first,person__last' will become '{ person: { first, last } }' rather than '{ person__first, person__last }' | false   |
| CSV Header          | When true, the first row is treated as a header row and each subsequent row is returned as an object keyed by those column names. When false, each row is returned as an array of values.                      | true    |

### Deserialize JSON {#deserializefromjson}

Deserialize JSON data

| Input | Comments                                                               | Default |
| ----- | ---------------------------------------------------------------------- | ------- |
| Data  | JSON text to deserialize so it can be referenced in a subsequent step. |         |

### Deserialize JSON Lines (.jsonl) {#deserializejsonl}

Transform .jsonl data to a JavaScript array

| Input      | Comments                                                                           | Default |
| ---------- | ---------------------------------------------------------------------------------- | ------- |
| JSONL Data | Newline-delimited JSON text with one JSON value per line. Empty lines are skipped. |         |

### Deserialize URL-encoded Form Data {#deserializeformdata}

Deserialize Form Data (x-www-form-urlencoded)

| Input | Comments                                                               | Default |
| ----- | ---------------------------------------------------------------------- | ------- |
| Data  | Form data to deserialize so it can be referenced in a subsequent step. |         |

### Deserialize XML {#deserializefromxml}

Deserialize XML data

| Input                     | Comments                                                                                                                                   | Default |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | ------- |
| Data                      | XML text to deserialize so it can be referenced in a subsequent step.                                                                      |         |
| Parse numbers as strings? | When true, numeric values in the XML (such as IDs or ZIP codes with leading zeros) are kept as strings instead of being parsed as numbers. | false   |

### Deserialize YAML {#deserializefromyaml}

Deserialize YAML data

| Input | Comments                                                               | Default |
| ----- | ---------------------------------------------------------------------- | ------- |
| Data  | YAML text to deserialize so it can be referenced in a subsequent step. |         |

### JavaScript Object to CSV {#binarytocsv}

Convert JavaScript Object to CSV

| Input | Comments                                 | Default |
| ----- | ---------------------------------------- | ------- |
| Data  | JavaScript Object data to convert to CSV |         |

### JavaScript Object to JSON {#binarytojson}

Convert JavaScript Object to JSON

| Input | Comments                                  | Default |
| ----- | ----------------------------------------- | ------- |
| Data  | JavaScript Object data to convert to JSON |         |

### JavaScript Object to XML {#binarytoxml}

Convert JavaScript Object to XML

| Input | Comments                                 | Default |
| ----- | ---------------------------------------- | ------- |
| Data  | JavaScript Object data to convert to XML |         |

### JavaScript Object to YAML {#binarytoyaml}

Convert JavaScript Object to YAML

| Input | Comments                                  | Default |
| ----- | ----------------------------------------- | ------- |
| Data  | JavaScript Object data to convert to YAML |         |

### JSON to CSV {#jsontocsv}

Convert JSON to CSV

| Input | Comments                    | Default |
| ----- | --------------------------- | ------- |
| Data  | JSON data to convert to CSV |         |

### JSON to XML {#jsontoxml}

Convert JSON to XML

| Input | Comments                    | Default |
| ----- | --------------------------- | ------- |
| Data  | JSON data to convert to XML |         |

### JSON to YAML {#jsontoyaml}

Convert JSON to YAML

| Input | Comments                     | Default |
| ----- | ---------------------------- | ------- |
| Data  | JSON data to convert to YAML |         |

### Pretty Print {#prettyprint}

Format data to be more human-readable

| Input | Comments                                                                                                                                                                  | Default |
| ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Data  | The value to format as indented JSON. Objects and arrays from a previous step are printed with two-space indentation; a plain string is returned as a quoted JSON string. |         |

### Serialize JSON Lines (.jsonl) {#serializejsonl}

Serialize an array of JavaScript objects into .jsonl

| Input                                    | Comments                                              | Default |
| ---------------------------------------- | ----------------------------------------------------- | ------- |
| Array of JavaScript Objects to serialize | Must be a reference to an array of JavaScript objects |         |

### Serialize URL-encoded Form Data {#serializeformdata}

Serialize Form Data (x-www-form-urlencoded)

| Input | Comments                                                                       | Default |
| ----- | ------------------------------------------------------------------------------ | ------- |
| Data  | A JSON object of key-value pairs to encode as an x-www-form-urlencoded string. |         |

### XML to CSV {#xmltocsv}

Convert XML to CSV

| Input                     | Comments                                                                                                                                   | Default |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | ------- |
| Data                      | XML data to convert to CSV                                                                                                                 |         |
| Parse numbers as strings? | When true, numeric values in the XML (such as IDs or ZIP codes with leading zeros) are kept as strings instead of being parsed as numbers. | false   |

### XML to JSON {#xmltojson}

Convert XML to JSON

| Input                     | Comments                                                                                                                                   | Default |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | ------- |
| Data                      | XML data to convert to JSON                                                                                                                |         |
| Parse numbers as strings? | When true, numeric values in the XML (such as IDs or ZIP codes with leading zeros) are kept as strings instead of being parsed as numbers. | false   |

### XML to YAML {#xmltoyaml}

Convert XML to YAML

| Input                     | Comments                                                                                                                                   | Default |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | ------- |
| Data                      | XML data to convert to YAML                                                                                                                |         |
| Parse numbers as strings? | When true, numeric values in the XML (such as IDs or ZIP codes with leading zeros) are kept as strings instead of being parsed as numbers. | false   |

### YAML to CSV {#yamltocsv}

Convert YAML to CSV

| Input | Comments                    | Default |
| ----- | --------------------------- | ------- |
| Data  | YAML data to convert to CSV |         |

### YAML to JSON {#yamltojson}

Convert YAML to JSON

| Input | Comments                     | Default |
| ----- | ---------------------------- | ------- |
| Data  | YAML data to convert to JSON |         |

### YAML to XML {#yamltoxml}

Convert YAML to XML

| Input | Comments                    | Default |
| ----- | --------------------------- | ------- |
| Data  | YAML data to convert to XML |         |
