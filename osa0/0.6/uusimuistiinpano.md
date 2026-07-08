sequenceDiagram
    user->>form: painaa 'lähetä' lähettääkseen uuden muistiinpanon
    form->>browser:
    browser->>server: POST JSON muotoinen muistiinpano [{ "content": "new note", "date": "2023-1-1" }, ... ]
    browser->>server: Content-type kertoo datan olevan JSON muotoinen
    server-->>browser: vastaa status koodilla 201 created