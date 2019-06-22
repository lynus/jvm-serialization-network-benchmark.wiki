<h3>Test Platform</h3>
OS:Linux
JVM:jikes rvm production config
Cores (incl HT):8

<h3>Disclaimer</h3>

This test focusses on en/decoding of a cyclefree data structure, but the featureset of the libraries compared differs a lot:
<ul><li>some serializers support cycle detection/object sharing others just write non-cyclic tree structures</li>
<li>some include full metadata in serialized output, some don't</li>
<li>some are cross platform, some are language specific</li>
<li>some are text based, some are binary,</li>
<li>some support versioning forward/backward, both, some don't</li></ul>

(See "ToolBehavior":wiki/ToolBehavior)
Other test data will yield different results (e.g. adding a non ascii char to every string :-) ). However the results give a raw estimation of library performance.


<h3>Serializers (no shared refs)</h3>
Benchmarks serializers
<ul><li>Only cycle free tree structures. An object referenced twice will be serialized twice.</li>
<li>no manual optimizations.</li>
<li>schema is known in advance (pre registration or even class generation). (Not all might make use of that)</li>
</ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x294&chd=t:1240,1909,835,1915,1018,4064,2716,5711,4343,6593,7044,12348,34763,43310|1508,1025,3100,2141,5354,3703,5243,4354,5986,5845,5788,11514,31363,235522&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,278832&chxr=1,0,278832&chxt=y,x&chxl=0:|json%2Fjson-lib%2Fdatabind|xml%2Fexi-manual|json%2Fgson%2Fdatabind|thrift|thrift-compact|json%2Fjackson-jr%2Fdatabind|msgpack%2Fdatabind|json%2Fprotostuff-runtime|flatbuffers|protostuff|kryo-auto-flat|colfer|protobuf|kryo-registered-flat'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x294&chd=t:136,150,152,151,152,152,189,331,205,241,263,252,273,268|80,86,89,91,90,91,83,9,147,183,208,220,215,221&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,489&chxr=1,0,489&chxt=y,x&chxl=0:|json%2Fgson%2Fdatabind|json%2Fjson-lib%2Fdatabind|json%2Fprotostuff-runtime|json%2Fjackson-jr%2Fdatabind|flatbuffers|thrift|xml%2Fexi-manual|kryo-auto-flat|thrift-compact|protostuff|protobuf|colfer|msgpack%2Fdatabind|kryo-registered-flat'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
kryo-registered-flat                  147    1240    1508    2748    216   136
protobuf                              526    1909    1025    2934    242   151
colfer                                131     835    3100    3935    241   152
kryo-auto-flat                        108    1915    2141    4056    272   189
protostuff                            172    1018    5354    6372    242   152
flatbuffers                           156    4064    3703    7767    424   241
json/protostuff-runtime               149    2716    5243    7959    472   252
msgpack/databind                      147    5711    4354   10065    236   150
json/jackson-jr/databind              148    4343    5986   10329    471   263
thrift-compact                        113    6593    5846   12438    243   152
thrift                                115    7044    5788   12832    352   205
json/gson/databind                    108   12348   11514   23862    489   268
xml/exi-manual                        113   34763   31363   66126    340   331
json/json-lib/databind                112   43310  235522  278832    488   273
</pre>



<h3>Full Object Graph Serializers</h3>
Contains serializer(-configurations)
<ul><li>supporting full object graph write/read. Object graph may contain cycles. If an Object is referenced twice, it will be so after deserialization.</li>
<li>nothing is known in advance, no class generation, no preregistering of classes. Everything is captured at runtime using e.g. reflection.</li>
<li>note this usually cannot be used cross language, however JSON/XML formats may enable cross language deserialization.</li>
</ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x154&chd=t:2432,3184,1239,1762,25044,27080,30748|2540,3159,5583,7322,123100,141436,179262&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,210010&chxr=1,0,210010&chxt=y,x&chxl=0:|json%2Fflexjson%2Fdatabind|stephenerialization|java-built-in-serializer|protostuff-graph-runtime|protostuff-graph|kryo-auto|kryo-registered'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x154&chd=t:146,152,154,200,282,520,522|88,90,90,90,224,372,574&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,1096&chxr=1,0,1096&chxt=y,x&chxl=0:|stephenerialization|java-built-in-serializer|json%2Fflexjson%2Fdatabind|kryo-auto|protostuff-graph-runtime|protostuff-graph|kryo-registered'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
kryo-registered                       136    2432    2540    4972    234   146
kryo-auto                             107    3184    3160    6343    290   200
protostuff-graph                      134    1239    5583    6822    242   152
protostuff-graph-runtime              108    1762    7322    9084    244   154
java-built-in-serializer              113   25044  123100  148144    892   520
stephenerialization                   555   27080  141436  168516   1096   522
json/flexjson/databind                109   30748  179262  210010    506   282
</pre>



<h3>Cross Lang Binary Serializers</h3>
Contains serializer(-configurations)
<ul><li>Only cycle free tree structures. An object referenced twice will be serialized twice.</li>
<li>schema is known in advance (pre registration, intermediate message description languages, class generation).</li>
</ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x174&chd=t:1909,835,920,4064,1527,5711,6593,7044|1025,3100,5424,3703,7108,4354,5845,5788&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,12832&chxr=1,0,12832&chxt=y,x&chxl=0:|thrift|thrift-compact|msgpack%2Fdatabind|protobuf%2Fprotostuff-runtime|flatbuffers|protobuf%2Fprotostuff|colfer|protobuf'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x174&chd=t:150,152,151,151,152,153,205,241|86,89,91,91,91,91,147,183&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,424&chxr=1,0,424&chxt=y,x&chxl=0:|flatbuffers|thrift|protobuf%2Fprotostuff-runtime|thrift-compact|protobuf%2Fprotostuff|protobuf|colfer|msgpack%2Fdatabind'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
protobuf                              526    1909    1025    2934    242   151
colfer                                131     835    3100    3935    241   152
protobuf/protostuff                   134     920    5424    6344    242   151
flatbuffers                           156    4064    3703    7767    424   241
protobuf/protostuff-runtime           148    1527    7107    8635    244   153
msgpack/databind                      147    5711    4354   10065    236   150
thrift-compact                        113    6593    5846   12438    243   152
thrift                                115    7044    5788   12832    352   205
</pre>



<h3>XML/JSon Serializers</h3>
<ul><li>text format based. Usually can be read by anybody. Frequently inline schema inside data.</li>
<li>Mixed regarding required preparation, object graph awareness (references).</li>
</ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x134&chd=t:2716,4343,12348,34763,30748,43310|5243,5986,11514,31363,179262,235522&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,278832&chxr=1,0,278832&chxt=y,x&chxl=0:|json%2Fjson-lib%2Fdatabind|json%2Fflexjson%2Fdatabind|xml%2Fexi-manual|json%2Fgson%2Fdatabind|json%2Fjackson-jr%2Fdatabind|json%2Fprotostuff-runtime'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x134&chd=t:331,263,252,273,268,282|9,208,220,215,221,224&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,506&chxr=1,0,506&chxt=y,x&chxl=0:|json%2Fflexjson%2Fdatabind|json%2Fgson%2Fdatabind|json%2Fjson-lib%2Fdatabind|json%2Fprotostuff-runtime|json%2Fjackson-jr%2Fdatabind|xml%2Fexi-manual'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
json/protostuff-runtime               149    2716    5243    7959    472   252
json/jackson-jr/databind              148    4343    5986   10329    471   263
json/gson/databind                    108   12348   11514   23862    489   268
xml/exi-manual                        113   34763   31363   66126    340   331
json/flexjson/databind                109   30748  179262  210010    506   282
json/json-lib/databind                112   43310  235522  278832    488   273
</pre>



<h3>Manually optimized Serializers</h3>
all flavours of manually optimized serializers. Handcoded and hardwired to exactly the benchmark's message structures.
<ul><li>illustrates what's possible, at what level generic approaches can be optimized in case
</li></ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x374&chd=t:958,1159,1688,2102,958,4401,6733,7320,5617,3663,5246,5375,5912,5495,6992,7665,10683,4623|1170,1498,3338,3515,5454,2161,2906,2388,4386,6653,5226,5256,5066,9684,10069,11062,10720,17893&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,22516&chxr=1,0,22516&chxt=y,x&chxl=0:|bson%2Fmongodb%2Fmanual|json%2Fgson%2Fmanual|xml%2Fjavolution%2Fmanual|xml%2Ffastinfo-manual|xml%2Fwoodstox-manual|datakernel|wobly|wobly-compact|xml%2Faalto-manual|msgpack%2Fmanual|avro-generic|avro-specific|java-manual|protostuff-manual|json%2Fprotostuff-manual|json%2Fjackson%2Fmanual|kryo-opt|kryo-manual'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x374&chd=t:132,133,135,135,143,137,150,152,155,151,290,242,262,262,268,268,268,273|79,80,89,89,85,91,86,90,99,107,90,210,209,209,216,220,220,215&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,488&chxr=1,0,488&chxt=y,x&chxl=0:|json%2Fargo%2Fmanual-tree|json%2Forg.json%2Fmanual-tree|json%2Fgson%2Fmanual-tree|json%2Fjsonij%2Fmanual-jpath|json%2Fgson%2Fmanual|json%2Fjackson%2Fmanual|json%2Fprotostuff-manual|xml%2Ffastinfo-manual|java-manual|wobly|protostuff-manual|msgpack%2Fmanual|datakernel|wobly-compact|avro-generic|avro-specific|kryo-opt|kryo-manual'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
kryo-manual                           151     958    1170    2128    211   132
kryo-opt                              108    1159    1498    2657    213   133
json/jackson/manual                   108    1688    3338    5026    471   262
json/protostuff-manual                109    2102    3515    5617    452   242
protostuff-manual                     142     958    5454    6412    242   152
java-manual                           144    4401    2161    6562    258   151
avro-specific                         144    6733    2906    9639    224   135
avro-generic                          776    7320    2388    9708    224   135
msgpack/manual                        108    5617    4386   10003    236   150
xml/aalto-manual                      112    3663    6653   10316    656   314
wobly-compact                          59    5246    5226   10472    228   143
wobly                                  59    5375    5256   10631    254   155
datakernel                            830    5912    5066   10978    228   137
xml/woodstox-manual                   108    5495    9684   15179    656   314
xml/fastinfo-manual                   113    6992   10069   17061    380   290
xml/javolution/manual                 108    7665   11062   18727    507   273
json/gson/manual                      149   10683   10720   21403    471   262
bson/mongodb/manual                   150    4623   17893   22516    498   285
json/gson/manual-tree                 108   12610   14624   27234    488   268
json/json-smart/manual-tree           113   14141   13388   27530    498   279
json/json.simple/manual               113   15826   18418   34244    498   279
json/org.json/manual-tree             108   15966   24262   40229    488   268
json/svenson/databind                 112   10672   36514   47186    501   281
json/jsonij/manual-jpath              108   48993   26956   75949    484   268
json/argo/manual-tree                 109  135344  141012  276356    488   273
</pre>



<h3>Cost of features</h3>
shows performance vs convenience of manually-selected libs.
<ul><li>cycle free, schema known at compile time, manual optimization: kryo-manual, msgpack/manual</li>
<li>cycle free, schema known at compile time: protostuff, fst-flat-pre, kryo-flat-pre. (note: protostuff uses class generation while the other two just require a list of classes to be written)</li>
<li>cycle free, schema UNKNOWN at compile time: fst-flat, kryo-flat, protostuff-runtime, msgpack/databind</li>
<li>full object graph awareness, schema UNKNOWN at compile time: fst, kryo.</li>
</ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x114&chd=t:958,1018,1595,5617,5711|1170,5354,6806,4386,4354&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,10065&chxr=1,0,10065&chxt=y,x&chxl=0:|msgpack%2Fdatabind|msgpack%2Fmanual|protostuff-runtime|protostuff|kryo-manual'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x114&chd=t:132,150,150,152,154|79,86,86,90,90&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,244&chxr=1,0,244&chxt=y,x&chxl=0:|protostuff-runtime|protostuff|msgpack%2Fdatabind|msgpack%2Fmanual|kryo-manual'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
kryo-manual                           151     958    1170    2128    211   132
protostuff                            172    1018    5354    6372    242   152
protostuff-runtime                    143    1595    6806    8401    244   154
msgpack/manual                        108    5617    4386   10003    236   150
msgpack/databind                      147    5711    4354   10065    236   150
</pre>

<h3>Full data</h3>


<pre>                                   create     ser   deser   total   size  +dfl
kryo-manual                           151     958    1170    2128    211   132
kryo-opt                              108    1159    1498    2657    213   133
kryo-registered-flat                  147    1240    1508    2748    216   136
protobuf                              526    1909    1025    2934    242   151
colfer                                131     835    3100    3935    241   152
kryo-auto-flat                        108    1915    2141    4056    272   189
kryo-registered                       136    2432    2540    4972    234   146
json/jackson/manual                   108    1688    3338    5026    471   262
json/protostuff-manual                109    2102    3515    5617    452   242
kryo-auto                             107    3184    3160    6343    290   200
protobuf/protostuff                   134     920    5424    6344    242   151
protostuff                            172    1018    5354    6372    242   152
protostuff-manual                     142     958    5454    6412    242   152
java-manual                           144    4401    2161    6562    258   151
protostuff-graph                      134    1239    5583    6822    242   152
flatbuffers                           156    4064    3703    7767    424   241
json/protostuff-runtime               149    2716    5243    7959    472   252
protostuff-runtime                    143    1595    6806    8401    244   154
protobuf/protostuff-runtime           148    1527    7107    8635    244   153
protostuff-graph-runtime              108    1762    7322    9084    244   154
avro-specific                         144    6733    2906    9639    224   135
avro-generic                          776    7320    2388    9708    224   135
msgpack/manual                        108    5617    4386   10003    236   150
msgpack/databind                      147    5711    4354   10065    236   150
xml/aalto-manual                      112    3663    6653   10316    656   314
json/jackson-jr/databind              148    4343    5986   10329    471   263
wobly-compact                          59    5246    5226   10472    228   143
wobly                                  59    5375    5256   10631    254   155
datakernel                            830    5912    5066   10978    228   137
thrift-compact                        113    6593    5846   12438    243   152
thrift                                115    7044    5788   12832    352   205
xml/woodstox-manual                   108    5495    9684   15179    656   314
xml/fastinfo-manual                   113    6992   10069   17061    380   290
xml/javolution/manual                 108    7665   11062   18727    507   273
json/gson/manual                      149   10683   10720   21403    471   262
bson/mongodb/manual                   150    4623   17893   22516    498   285
json/gson/databind                    108   12348   11514   23862    489   268
json/gson/manual-tree                 108   12610   14624   27234    488   268
json/json-smart/manual-tree           113   14141   13388   27530    498   279
json/json.simple/manual               113   15826   18418   34244    498   279
json/org.json/manual-tree             108   15966   24262   40229    488   268
json/svenson/databind                 112   10672   36514   47186    501   281
xml/exi-manual                        113   34763   31363   66126    340   331
json/jsonij/manual-jpath              108   48993   26956   75949    484   268
java-built-in-serializer              113   25044  123100  148144    892   520
stephenerialization                   555   27080  141436  168516   1096   522
json/flexjson/databind                109   30748  179262  210010    506   282
json/argo/manual-tree                 109  135344  141012  276356    488   273
json/json-lib/databind                112   43310  235522  278832    488   273
</pre>



<pre>                                   Effort          Format         Structure  Misc
kryo-manual                        MANUAL_OPT      BINARY         FLAT_TREE  [] complete manual optimization                             
kryo-opt                           MANUAL_OPT      BINARY         FLAT_TREE  [] manual optimization                                      
kryo-registered-flat               CLASSES_KNOWN   BINARY         FLAT_TREE  [] class registration, no references (typical usage)        
protobuf                           CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  []                                                          
colfer                             CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  [] generated code                                           
kryo-auto-flat                     ZERO_KNOWLEDGE  BINARY         FLAT_TREE  [] no class registration, no references                     
kryo-registered                    CLASSES_KNOWN   BINARY         FULL_GRAPH [] class registration, references (typical usage)           
json/jackson/manual                MANUAL_OPT      JSON           FLAT_TREE  []                                                          
json/protostuff-manual             MANUAL_OPT      JSON           FLAT_TREE  [] json + manual                                            
kryo-auto                          ZERO_KNOWLEDGE  BINARY         FULL_GRAPH [] no class registration, references                        
protobuf/protostuff                CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  [] protobuf + generated code                                
protostuff                         CLASSES_KNOWN   BINARY         FLAT_TREE  [] generated code                                           
protostuff-manual                  MANUAL_OPT      BINARY         FLAT_TREE  [] manual                                                   
java-manual                        MANUAL_OPT      BINARY         FLAT_TREE  []                                                          
protostuff-graph                   CLASSES_KNOWN   BINARY         FULL_GRAPH [] graph + generated code                                   
flatbuffers                        CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  []                                                          
json/protostuff-runtime            ZERO_KNOWLEDGE  JSON           FLAT_TREE  [] json + reflection                                        
protostuff-runtime                 ZERO_KNOWLEDGE  BINARY         FLAT_TREE  [] reflection                                               
protobuf/protostuff-runtime        ZERO_KNOWLEDGE  BIN_CROSSLANG  FLAT_TREE  [] protobuf + reflection                                    
protostuff-graph-runtime           ZERO_KNOWLEDGE  BINARY         FULL_GRAPH [] graph + reflection                                       
avro-specific                      MANUAL_OPT      BIN_CROSSLANG  UNKNOWN    []                                                          
avro-generic                       MANUAL_OPT      BIN_CROSSLANG  FLAT_TREE  []                                                          
msgpack/manual                     MANUAL_OPT      BIN_CROSSLANG  FLAT_TREE  [] uses positional (column) layout (instead of Maps std impl uses) to eliminate use of names
msgpack/databind                   CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  [] uses positional (column) layout (instead of Maps std impl uses) to eliminate use of names
xml/aalto-manual                   MANUAL_OPT      XML            UNKNOWN    []                                                          
json/jackson-jr/databind           ZERO_KNOWLEDGE  JSON           FLAT_TREE  []                                                          
wobly-compact                      MANUAL_OPT      BINARY         FLAT_TREE  []                                                          
wobly                              MANUAL_OPT      BINARY         FLAT_TREE  []                                                          
datakernel                         MANUAL_OPT      BINARY         FLAT_TREE  [] manually optimized                                       
thrift-compact                     CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  []                                                          
thrift                             CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  []                                                          
xml/woodstox-manual                MANUAL_OPT      XML            UNKNOWN    []                                                          
xml/fastinfo-manual                MANUAL_OPT      XML            UNKNOWN    []                                                          
xml/javolution/manual              MANUAL_OPT      XML            FLAT_TREE  []                                                          
json/gson/manual                   MANUAL_OPT      JSON           FLAT_TREE  []                                                          
bson/mongodb/manual                MANUAL_OPT      BIN_CROSSLANG  FLAT_TREE  []                                                          
json/gson/databind                 ZERO_KNOWLEDGE  JSON           FLAT_TREE  []                                                          
json/gson/manual-tree              MANUAL_OPT      JSON           FLAT_TREE  []                                                          
json/json-smart/manual-tree        MANUAL_OPT      JSON           FLAT_TREE  []                                                          
json/json.simple/manual            MANUAL_OPT      JSON           FLAT_TREE  []                                                          
json/org.json/manual-tree          MANUAL_OPT      JSON           FLAT_TREE  []                                                          
json/svenson/databind              MANUAL_OPT      JSON           FLAT_TREE  []                                                          
xml/exi-manual                     ZERO_KNOWLEDGE  XML            UNKNOWN    []                                                          
json/jsonij/manual-jpath           MANUAL_OPT      JSON           FLAT_TREE  []                                                          
java-built-in-serializer           ZERO_KNOWLEDGE  BINARY         FULL_GRAPH []                                                          
stephenerialization                ZERO_KNOWLEDGE  BINARY         FULL_GRAPH [] null                                                     
json/flexjson/databind             ZERO_KNOWLEDGE  JSON           FULL_GRAPH []                                                          
json/argo/manual-tree              MANUAL_OPT      JSON           FLAT_TREE  []                                                          
json/json-lib/databind             ZERO_KNOWLEDGE  JSON           FLAT_TREE  []                                                          
</pre>

