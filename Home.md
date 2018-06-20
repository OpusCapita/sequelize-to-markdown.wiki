## Members

<dl>
<dt><a href="#DefaultConfig">DefaultConfig</a></dt>
<dd><p>Defines a default configuration with all possible configuration options.</p>
</dd>
</dl>

## Functions

<dl>
<dt><a href="#render">render(config)</a></dt>
<dd><p>Parses and renders sequelize models. Depending on the provided configuration, this method will send its
output to different locations.</p>
</dd>
<dt><a href="#parse">parse(config)</a> ⇒ <code>object</code></dt>
<dd><p>Parses sequelize models and returns a data structure with the required data.</p>
</dd>
</dl>

<a name="DefaultConfig"></a>

## DefaultConfig
Defines a default configuration with all possible configuration options.

**Kind**: global variable  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| fieldBlacklist | <code>array</code> | A list of field names not to include in the output. |
| models | <code>object</code> | Model related configuration. |
| models.paths | <code>array</code> | A list of source paths to look for models. This may contain files and directories. |
| models.pathBlacklist | <code>array</code> | A list of files or directories not to include. May contain absolute and relative paths. |
| models.recursive | <code>boolean</code> | Whenever to walk recursively through proviced directory paths. |
| models.initFunction | <code>string</code> | Name of a initialization to call on each model file included. |
| models.initConfig | <code>object</code> | Configuration object to be passed when a model file gets initialized. |
| models.directoryFiler | <code>RegExp</code> | Regular Expression for more advanced filtering of directories to include. |
| models.fileFilter | <code>RegExp</code> | Regular Expression for more advanced filtering of files to include. |
| input | <code>object</code> | Input configuration. |
| input.templateFile | <code>string</code> | Nunjucks template file used to create templated output. |
| output | <code>object</code> | Output configuration. |
| output.type | [<code>OutputType</code>](#OutputType) | Output type configuration. |
| output.file | <code>object</code> | Configuration for OutputType.File. |
| output.file.splitting | [<code>FileSplitting</code>](#FileSplitting) | Defines on how file output should be generated. |
| output.file.path | <code>string</code> | Depending on the splitting option a single file or a directory path. |
| output.file.extension | <code>string</code> | Extension to add to each output file if *path* does not aleady represent a file path. |
| output.contentFilter | <code>function</code> | Provides a post-render content filter. |
| sequelize | <code>object</code> | Configuration passed to the constructor of sequelize. |

<a name="OutputType"></a>

## OutputType
Enumeration providing a list of all built-in output types.

**Kind**: global enum  
**Properties**

| Name | Default | Description |
| --- | --- | --- |
| ReturnOnly | <code>ReturnOnly</code> | Just return a string. |
| StdOut | <code>StdOut</code> | Print all to stdout. |
| File | <code>File</code> | Write everything to files. |

<a name="FileSplitting"></a>

## FileSplitting
Enumeration providing a list of all possible file output types.

**Kind**: global enum  
**Properties**

| Name | Default | Description |
| --- | --- | --- |
| AllInOne | <code>AllInOne</code> | Put all results into one big file. |
| OnePerClass | <code>OnePerClass</code> | Create one result file per class/entity. |
| AsInSource | <code>AsInSource</code> | Output results the way they where defined together in the corresponding source files. |

<a name="render"></a>

## render(config)
Parses and renders sequelize models. Depending on the provided configuration, this method will send its
output to different locations.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| config | <code>object</code> | Configuration based on the options provided by [DefaultConfig](#defaultconfig). |

<a name="parse"></a>

## parse(config) ⇒ <code>object</code>
Parses sequelize models and returns a data structure with the required data.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| config | <code>object</code> | Configuration based on the options provided by [DefaultConfig](#defaultconfig) |

