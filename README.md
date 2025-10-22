# Syncfusion JavaScript CSP Example

This comprehensive example demonstrates how to implement Syncfusion JavaScript (Essential JS 2) components with a strict Content Security Policy (CSP). The sample specifically showcases the Grid control while adhering to security best practices through CSP implementation.

## Overview

Content Security Policy (CSP) is a crucial security feature that helps protect web applications from various types of attacks, particularly Cross-Site Scripting (XSS) attacks. 

## Getting Started

1. **Clone the Repository**
   ```bash
   git clone https://github.com/syncfusion/ej2-javascript-csp-example.git
   cd ej2-javascript-csp-example
   ```

2. **Run the Application**
   - Open the `index.html` file in your preferred web browser
   - The application will load with all CSP restrictions in place
   - Observe the Grid component functioning under strict CSP

## CSP Configuration

The example implements the following CSP directives:

```html
<meta http-equiv="Content-Security-Policy" content="default-src 'self'; script-src 'self' 'nonce-example123';">
```

## Additional Resources

- [Content Security Policy Documentation](https://ej2.syncfusion.com/javascript/documentation/common/troubleshoot/content-security-policy)
- [Syncfusion JavaScript Grid Documentation](https://ej2.syncfusion.com/javascript/documentation/grid/getting-started/)
