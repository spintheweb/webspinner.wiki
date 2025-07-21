| Client                           | Action                                  | Server                                 |
|----------------------------------------|-----------------------------------------|---------------------------------------------|
| Initial user request                   | → Requests page                         | Returns HTML page template with onload script. |
|                                         |                                         | HTML template includes onload script             |
| Execute onload    | Establishes WebSocket connection | Upgrade from HTTP to WebSocket. Send via websocket the contents that should be requested |
|                                         |                                         | Sends list of contents to request via WebSocket   |
| Request resolves to page or content    | Sends HEAD request via WebSocket        | Responds with initial data                  |
| Interacts with UI (e.g., clicks)       | Sends PATCH/PUT/GET via WebSocket       | Processes request, updates state            |
| Receives PATCH/PUT/GET response        | Updates DOM dynamically                 | Sends updated content/data                  |
| Requests modal/dialog                  | Sends request for modal via WebSocket   | Sends modal HTML/data                       |
| Loads dynamic articles/scripts         | Requests missing content via WebSocket  | Sends article/script content                |
| Submits form/data                      | Sends form data via WebSocket           | Validates, saves, responds                  |
| Receives confirmation/error            | Displays feedback to user               | Sends confirmation/error message            |
| Requests page or content               | Sends request for page or content       | Sends requested page/content                |
