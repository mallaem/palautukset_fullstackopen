sequenceDiagram
    user->>form: painaa 'tallenna'
    form->>browser: data syötetty lomakkeelle
    browser->>server: POST new_note
    server-->>browser: redirect 302
    browser->>browser: reload notes