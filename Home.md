Askey is a virtual keyboard shortcuts.

This wiki contains information about how translating askey to Non-English. The files to be translating are inside folder "_layouts/dic" at branch gh-pages. 

Follow this structure of nomenclature: Program+languagecode to naming it.

ex:
     
    gimp_es.md

Where program name is GIMP and the language is es (Spanish).

Look this example code in english of gimp_en.md

    ---
    layout: main_gimp
    t:
     en:
    #Tooltip_Key_fn_etc
      l_tkeyesc: "Close Windows"
    ---

To translate it to portuguese (pt)

    ---
    layout: main_gimp
    t:
     pt:
    #Tooltip_Key_fn_etc
      l_tkeyesc: "fechar janelas"
    ---
All content inside the quotation marks should be translated, not change the block spaces 

[t] 1 space

[language] 2 spaces

[function] 3 spaces