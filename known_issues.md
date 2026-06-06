# Known Issues

- XSS Risk: The application uses innerHTML to dynamically update the DOM in the updatePreview function.
  However, this edu-quiz app does not accept free-form text input from users; user interactions are
  limited to button clicks and category selection. Therefore, the actual XSS risk is low in practice.
  For applications that do accept user-generated content, input sanitization would be recommended.

- Note: The _meta.json file shows app_name as "md-preview" which appears to be incorrect for this
  edu-quiz application. This metadata discrepancy should be corrected in a future update.

Recorded during QA test on $(date).
