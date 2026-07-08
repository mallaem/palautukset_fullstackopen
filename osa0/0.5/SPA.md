sequenceDiagram
    browser->>server: load JS
    note left of server: execute JS in browser
    server-->>browser: get notes
    note right of browser: using JS get JSON form notes and add notes' HTML elements using DOM-api 