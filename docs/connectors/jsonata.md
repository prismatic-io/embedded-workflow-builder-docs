---
title: JSONata Connector
sidebar_label: JSONata
description: Transform data using the JSONata query and transformation language.
---

![JSONata](./assets/jsonata.png#connector-icon)
Transform data using the JSONata query and transformation language.

## Actions

### Transform {#transform}

Transform data using JSONata

| Input      | Comments                                                                                                                                                                                                       | Default |
| ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Expression | The JSONata expression to evaluate against the data. The result can be any JSON value, such as a string, number, object or array.                                                                              |         |
| Data       | The data to evaluate the expression against: a JSON object, array or scalar. A string that is not JSON is used as a plain string, unless its first non-space character is [ or {, which fails as invalid JSON. |         |
