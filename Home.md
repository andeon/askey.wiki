Askey is a virtual keyboard shortcuts.

This wiki contains information about how translating askey to Non-English. The files to be translating are inside folder "_layouts/dic" at branch gh-pages. 

Follow this structure of nomenclature: Program+LanguageCode to naming it.

ex:
     
    gimp_es.md

Where program name is GIMP and the language is es (Spanish).

Look this example code in english of gimp_en.md

    ---
    layout: main_gimp
    t:
     en:
      tooltip_esc: "Close Dialogs"
      tooltip_f1: "Help"
    ---

To translate it for portuguese (pt) of gimp_pt.md

    ---
    layout: main_gimp
    t:
     pt:
      tooltip_esc: "Fechar Diálogos"
      tooltip_f1: "Ajuda"
    ---

Or translate it for Spanish (es) of gimp_es.md

    ---
    layout: main_gimp
    t:
     es:
      tooltip_esc: "Cerrar diálogo"
      tooltip_f1: "Ayuda"
    ---


All content inside the quotation marks should be translated, not change the block spaces 

(t:) 0 space

(Language Code:) 1 spaces

(functions of Shortcut Keys) 2 spaces