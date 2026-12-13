# pd4ml — PD4ML for Ruby

HTML and CSS to **PDF**, **PDF/A**, **PDF/UA**, **PDF/X**, **ZUGFeRD/Factur-X**, **DOCX**, **RTF**, **Markdown** and
**images** from Ruby, with the complete public [PD4ML](https://pd4ml.com) API. The v42 layout
engine is the default.

```ruby
require 'pd4ml'

pd = Pd4ml::PD4ML.new
pd.set_page_size(Pd4ml::PageSize::A4)
pd.set_page_footer('<div style="text-align:right">page $[page] of $[total]</div>', 24, '1+')
pd.read_html_string('<h1>Hello, PDF</h1><p>Generated with <b>PD4ML</b>.</p>')
pd.write_pdf('hello.pdf')          # or pdf = pd.write_pdf (a binary String), or an IO
```

## Installation

```
gem install pd4ml
pd4ml install            # optional: otherwise the first use downloads PD4ML
```

or `gem 'pd4ml'` in the `Gemfile`. The gem is on RubyGems (<https://rubygems.org/gems/pd4ml>);
its contents and releases are also on GitHub (<https://github.com/zxfr/pd4ml-ruby>).

Requirements:

- Ruby 3.1 or later.
- Java 8 or later, found through `PD4ML_JAVA`, `JAVA_HOME` or the `PATH`.

PD4ML itself is downloaded from <https://pd4ml.com/maven2>: by default the most recent release from
4.2.0 on, plus the Bouncy Castle jars it needs for encryption and signing. Every file is checked
against its SHA-1 checksum. The download happens with `pd4ml install`, or on first use
(`PD4ML_AUTO_INSTALL=0` turns that off). Builds are stored per user
(`%LOCALAPPDATA%\pd4ml-ruby`, `~/.cache/pd4ml-ruby`, or `PD4ML_HOME`).

The gem's PD4ML 4.2 API (`read_eml`/`read_mht`, `add_allowed_resource_location`, XMP
`add_metadata`, the DOM API) needs PD4ML 4.2, so the default is the most
recent release from 4.2.0 on. `pd4ml install 4.1.2` installs the
4.1 release instead (the rest of the API works with it). See [Install PD4ML](docs/guide.md#22-install-pd4ml).

To use a PD4ML jar of your own, set `PD4ML_CLASSPATH`, set `PD4ML_CLASSPATH_FILE`, or call
`Pd4ml.configure(classpath: [...])`.

## How it works

PD4ML is a Java library. The gem starts it once per process in a small bridge process and calls
it over a pipe. Every class and method is available:

- by its Java name (`setPageSize`) or Ruby-style (`set_page_size`, `use_ttf`, `demo_mode?`);
- constants as Ruby constants (`Pd4ml::PageSize::A4`, `Pd4ml::Constants::AllowPrint`);
- any other Java class through `Pd4ml::Java.type`.

The gem adds Ruby I/O on top: paths, URLs, binary Strings and IO objects in and out, and blocks
for progress listeners. Several processes can share one bridge server: run `pd4ml serve` and set
`PD4ML_BRIDGE=tcp://127.0.0.1:8723`.

With PD4ML 4.2, the gem also reads e-mail messages and saved web pages (`read_eml`, `read_mht`; DMS
and UA editions),
and gives access to the parsed document before it is written (`get_document`, `layout`: the DOM
API of the DMS and UA editions, whose lists come back as Ruby Arrays). See the
[guide](docs/guide.md#516-e-mail-messages-and-saved-web-pages).

Newer PD4ML builds add, and the gem follows (with an older build, the error names the version
needed):

- **JavaScript** (PD4ML 4.2.1; DMS and UA editions): `pd.enable_javascript` runs the scripts of
  the document before it is laid out, `pd.javascript_messages` returns what they logged. It needs
  Mozilla Rhino on the classpath: `pd4ml install --rhino` downloads it (`org.mozilla:rhino`
  1.7.15 from Maven Central) with PD4ML. [Guide](docs/guide.md#522-javascript-in-documents).
- **The Chrome layout engine** (PD4ML 4.2.1): `Pd4ml::PD4ML.new(engine: :chrome)` takes the layout
  of a Chrome, Chromium or Edge on the machine; `pd.engine_available?(:chrome)` tells whether it
  can. It needs the driver jar `pd4ml-chrome-<version>.jar` from the PD4ML download on the
  classpath. [Guide](docs/guide.md#523-the-chrome-layout-engine).
- **PDF/X** for commercial printing (PD4ML 4.3.0; UA edition):
  `pd.write_pdf('print.pdf', spec: Pd4ml::PdfSpec::PDFX_4)`, also `PDFX_3` and `PDFX_1A`.
  [Guide](docs/guide.md#58-pdfa-and-pdfua).

`pd4ml install` does not download the Chrome driver jar: add it (or a Rhino jar of your own, 1.7.14
or later) with `Pd4ml.configure(classpath: [...])` or `PD4ML_CLASSPATH`, see
[Add-on jars](docs/guide.md#23-other-ways-to-provide-pd4ml).

## Command line

```
pd4ml install [VERSION] [--snapshots] [--rhino]
                                        download PD4ML (default: 4.2, see above) or update it;
                                        --rhino: with Mozilla Rhino, for JavaScript
pd4ml list                              versions in the repository
pd4ml version                           the PD4ML version in use
pd4ml convert in.html out.pdf [--page-size A4 --landscape --spec pdf/a-2b --javascript ...]
pd4ml serve [--port 8723]               a shared bridge server
```

## Documentation

- [User guide](docs/guide.md): installation, the bridge, use cases, tips, troubleshooting
- [API reference](docs/api.md): every PD4ML class and method with its Ruby name
- [PD4ML documentation](https://pd4ml.com/docs/)

## License

The gem is provided by PD4ML. PD4ML is commercial software: without a license it runs in
evaluation mode and watermarks its output. See [licensing](https://pd4ml.com/docs/#3.-licensing).
