# Extensions to mmtk-core's eBPF timeline tools

The `capture_ruby_mmtk.bt` and `visualize_ruby_mmtk.py` scripts extends the `capture.py` and
`visualize.py` scripts in *MMTk core*.  Currently, they add additional statistics to the timeline
visualization, including:

-   statistics about potential pinning parents
-   statistics about `obj_free` candidates
-   statistics about weak references

Note: They are *not* for the `ruby/tool/timeline/capture.rb` or `ruby/tool/timeline/visualize.rb`
scripts, which are for CRuby's default GC.

# How to use

Capture:

```bash
/path/to/mmtk-core/tools/tracing/timeline/capture.py \
    -x /path/to/this/repo/tools/timeline/capture_ruby_mmtk.bt \
    -m /path/to/librubygc.mmtk.so \
    > my-log-file.log
```

Visualize:


```bash
/path/to/mmtk-core/tools/tracing/timeline/visualize.py \
    -x /path/to/this/repo/tools/timeline/visualize_ruby_mmtk.py \
    my-log-file.log
```

Then open https://www.ui.perfetto.dev/ and load the generated `my-log-file.log.json.gz` file to show
the timeline.

Click one of the the "GC" bars, and the statistics will be shown in the Arguments section of the
lower part of the window.  You can also click on individual work packets to show statistics for
those particular work packets.
