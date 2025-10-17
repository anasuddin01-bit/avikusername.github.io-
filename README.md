# avikusername.github.io-[index.html](https://github.com/user-attachments/files/22968779/index.html)
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI CV Maker</title>
    <style>
        /* Design System Variables */
        :root {
          /* Primitive Color Tokens */
          --color-white: rgba(255, 255, 255, 1);
          --color-black: rgba(0, 0, 0, 1);
          --color-cream-50: rgba(252, 252, 249, 1);
          --color-cream-100: rgba(255, 255, 253, 1);
          --color-gray-200: rgba(245, 245, 245, 1);
          --color-gray-300: rgba(167, 169, 169, 1);
          --color-gray-400: rgba(119, 124, 124, 1);
          --color-slate-500: rgba(98, 108, 113, 1);
          --color-brown-600: rgba(94, 82, 64, 1);
          --color-charcoal-700: rgba(31, 33, 33, 1);
          --color-charcoal-800: rgba(38, 40, 40, 1);
          --color-slate-900: rgba(19, 52, 59, 1);
          --color-teal-300: rgba(50, 184, 198, 1);
          --color-teal-400: rgba(45, 166, 178, 1);
          --color-teal-500: rgba(33, 128, 141, 1);
          --color-teal-600: rgba(29, 116, 128, 1);
          --color-teal-700: rgba(26, 104, 115, 1);
          --color-teal-800: rgba(41, 150, 161, 1);
          --color-red-400: rgba(255, 84, 89, 1);
          --color-red-500: rgba(192, 21, 47, 1);
          --color-orange-400: rgba(230, 129, 97, 1);
          --color-orange-500: rgba(168, 75, 47, 1);
        
          /* RGB versions for opacity control */
          --color-brown-600-rgb: 94, 82, 64;
          --color-teal-500-rgb: 33, 128, 141;
          --color-slate-900-rgb: 19, 52, 59;
          --color-slate-500-rgb: 98, 108, 113;
          --color-red-500-rgb: 192, 21, 47;
          --color-red-400-rgb: 255, 84, 89;
          --color-orange-500-rgb: 168, 75, 47;
          --color-orange-400-rgb: 230, 129, 97;
        
          /* Background color tokens (Light Mode) */
          --color-bg-1: rgba(59, 130, 246, 0.08);
          --color-bg-2: rgba(245, 158, 11, 0.08);
          --color-bg-3: rgba(34, 197, 94, 0.08);
          --color-bg-4: rgba(239, 68, 68, 0.08);
          --color-bg-5: rgba(147, 51, 234, 0.08);
          --color-bg-6: rgba(249, 115, 22, 0.08);
          --color-bg-7: rgba(236, 72, 153, 0.08);
          --color-bg-8: rgba(6, 182, 212, 0.08);
        
          /* Semantic Color Tokens (Light Mode) */
          --color-background: var(--color-cream-50);
          --color-surface: var(--color-cream-100);
          --color-text: var(--color-slate-900);
          --color-text-secondary: var(--color-slate-500);
          --color-primary: var(--color-teal-500);
          --color-primary-hover: var(--color-teal-600);
          --color-primary-active: var(--color-teal-700);
          --color-secondary: rgba(var(--color-brown-600-rgb), 0.12);
          --color-secondary-hover: rgba(var(--color-brown-600-rgb), 0.2);
          --color-secondary-active: rgba(var(--color-brown-600-rgb), 0.25);
          --color-border: rgba(var(--color-brown-600-rgb), 0.2);
          --color-btn-primary-text: var(--color-cream-50);
          --color-card-border: rgba(var(--color-brown-600-rgb), 0.12);
          --color-card-border-inner: rgba(var(--color-brown-600-rgb), 0.12);
          --color-error: var(--color-red-500);
          --color-success: var(--color-teal-500);
          --color-warning: var(--color-orange-500);
          --color-info: var(--color-slate-500);
          --color-focus-ring: rgba(var(--color-teal-500-rgb), 0.4);
          --color-select-caret: rgba(var(--color-slate-900-rgb), 0.8);
        
          /* Typography */
          --font-family-base: "FKGroteskNeue", "Geist", "Inter", -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
          --font-family-mono: "Berkeley Mono", ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
          --font-size-xs: 11px;
          --font-size-sm: 12px;
          --font-size-base: 14px;
          --font-size-md: 14px;
          --font-size-lg: 16px;
          --font-size-xl: 18px;
          --font-size-2xl: 20px;
          --font-size-3xl: 24px;
          --font-size-4xl: 30px;
          --font-weight-normal: 400;
          --font-weight-medium: 500;
          --font-weight-semibold: 550;
          --font-weight-bold: 600;
          --line-height-tight: 1.2;
          --line-height-normal: 1.5;
          --letter-spacing-tight: -0.01em;
        
          /* Spacing */
          --space-0: 0;
          --space-1: 1px;
          --space-2: 2px;
          --space-4: 4px;
          --space-6: 6px;
          --space-8: 8px;
          --space-10: 10px;
          --space-12: 12px;
          --space-16: 16px;
          --space-20: 20px;
          --space-24: 24px;
          --space-32: 32px;
        
          /* Border Radius */
          --radius-sm: 6px;
          --radius-base: 8px;
          --radius-md: 10px;
          --radius-lg: 12px;
          --radius-full: 9999px;
        
          /* Shadows */
          --shadow-xs: 0 1px 2px rgba(0, 0, 0, 0.02);
          --shadow-sm: 0 1px 3px rgba(0, 0, 0, 0.04), 0 1px 2px rgba(0, 0, 0, 0.02);
          --shadow-md: 0 4px 6px -1px rgba(0, 0, 0, 0.04), 0 2px 4px -1px rgba(0, 0, 0, 0.02);
          --shadow-lg: 0 10px 15px -3px rgba(0, 0, 0, 0.04), 0 4px 6px -2px rgba(0, 0, 0, 0.02);
          --shadow-inset-sm: inset 0 1px 0 rgba(255, 255, 255, 0.15), inset 0 -1px 0 rgba(0, 0, 0, 0.03);
        
          /* Animation */
          --duration-fast: 150ms;
          --duration-normal: 250ms;
          --ease-standard: cubic-bezier(0.16, 1, 0.3, 1);
        
          /* Layout */
          --container-sm: 640px;
          --container-md: 768px;
          --container-lg: 1024px;
          --container-xl: 1280px;
        }
        
        /* Dark mode colors */
        @media (prefers-color-scheme: dark) {
          :root {
            --color-gray-400-rgb: 119, 124, 124;
            --color-teal-300-rgb: 50, 184, 198;
            --color-gray-300-rgb: 167, 169, 169;
            --color-gray-200-rgb: 245, 245, 245;
        
            --color-bg-1: rgba(29, 78, 216, 0.15);
            --color-bg-2: rgba(180, 83, 9, 0.15);
            --color-bg-3: rgba(21, 128, 61, 0.15);
            --color-bg-4: rgba(185, 28, 28, 0.15);
            --color-bg-5: rgba(107, 33, 168, 0.15);
            --color-bg-6: rgba(194, 65, 12, 0.15);
            --color-bg-7: rgba(190, 24, 93, 0.15);
            --color-bg-8: rgba(8, 145, 178, 0.15);
        
            --color-background: var(--color-charcoal-700);
            --color-surface: var(--color-charcoal-800);
            --color-text: var(--color-gray-200);
            --color-text-secondary: rgba(var(--color-gray-300-rgb), 0.7);
            --color-primary: var(--color-teal-300);
            --color-primary-hover: var(--color-teal-400);
            --color-primary-active: var(--color-teal-800);
            --color-secondary: rgba(var(--color-gray-400-rgb), 0.15);
            --color-secondary-hover: rgba(var(--color-gray-400-rgb), 0.25);
            --color-secondary-active: rgba(var(--color-gray-400-rgb), 0.3);
            --color-border: rgba(var(--color-gray-400-rgb), 0.3);
            --color-error: var(--color-red-400);
            --color-success: var(--color-teal-300);
            --color-warning: var(--color-orange-400);
            --color-info: var(--color-gray-300);
            --color-focus-ring: rgba(var(--color-teal-300-rgb), 0.4);
            --color-btn-primary-text: var(--color-slate-900);
            --color-card-border: rgba(var(--color-gray-400-rgb), 0.2);
            --color-card-border-inner: rgba(var(--color-gray-400-rgb), 0.15);
            --shadow-inset-sm: inset 0 1px 0 rgba(255, 255, 255, 0.1), inset 0 -1px 0 rgba(0, 0, 0, 0.15);
            --color-select-caret: rgba(var(--color-gray-200-rgb), 0.8);
          }
        }
        
        /* Base styles */
        html {
          font-size: var(--font-size-base);
          font-family: var(--font-family-base);
          line-height: var(--line-height-normal);
          color: var(--color-text);
          background-color: var(--color-background);
          -webkit-font-smoothing: antialiased;
          box-sizing: border-box;
        }
        
        body {
          margin: 0;
          padding: 0;
          min-height: 100vh;
        }
        
        *, *::before, *::after {
          box-sizing: inherit;
        }
        
        /* Typography */
        h1, h2, h3, h4, h5, h6 {
          margin: 0;
          font-weight: var(--font-weight-semibold);
          line-height: var(--line-height-tight);
          color: var(--color-text);
          letter-spacing: var(--letter-spacing-tight);
        }
        
        h1 { font-size: var(--font-size-4xl); }
        h2 { font-size: var(--font-size-3xl); }
        h3 { font-size: var(--font-size-2xl); }
        h4 { font-size: var(--font-size-xl); }
        h5 { font-size: var(--font-size-lg); }
        h6 { font-size: var(--font-size-md); }
        
        p {
          margin: 0 0 var(--space-16) 0;
        }
        
        /* Buttons */
        .btn {
          display: inline-flex;
          align-items: center;
          justify-content: center;
          padding: var(--space-8) var(--space-16);
          border-radius: var(--radius-base);
          font-size: var(--font-size-base);
          font-weight: 500;
          line-height: 1.5;
          cursor: pointer;
          transition: all var(--duration-normal) var(--ease-standard);
          border: none;
          text-decoration: none;
          position: relative;
        }
        
        .btn:focus-visible {
          outline: none;
          box-shadow: 0 0 0 3px var(--color-focus-ring);
        }
        
        .btn--primary {
          background: var(--color-primary);
          color: var(--color-btn-primary-text);
        }
        
        .btn--primary:hover {
          background: var(--color-primary-hover);
        }
        
        .btn--secondary {
          background: var(--color-secondary);
          color: var(--color-text);
        }
        
        .btn--secondary:hover {
          background: var(--color-secondary-hover);
        }
        
        .btn--outline {
          background: transparent;
          border: 1px solid var(--color-border);
          color: var(--color-text);
        }
        
        .btn--outline:hover {
          background: var(--color-secondary);
        }
        
        .btn--sm {
          padding: var(--space-4) var(--space-12);
          font-size: var(--font-size-sm);
        }
        
        .btn--lg {
          padding: var(--space-12) var(--space-24);
          font-size: var(--font-size-lg);
        }
        
        .btn--full-width {
          width: 100%;
        }
        
        .btn:disabled {
          opacity: 0.5;
          cursor: not-allowed;
        }
        
        /* Form elements */
        .form-control {
          display: block;
          width: 100%;
          padding: var(--space-8) var(--space-12);
          font-size: var(--font-size-md);
          line-height: 1.5;
          color: var(--color-text);
          background-color: var(--color-surface);
          border: 1px solid var(--color-border);
          border-radius: var(--radius-base);
          transition: border-color var(--duration-fast) var(--ease-standard);
        }
        
        .form-control:focus {
          border-color: var(--color-primary);
          outline: 2px solid var(--color-primary);
        }
        
        .form-label {
          display: block;
          margin-bottom: var(--space-8);
          font-weight: var(--font-weight-medium);
          font-size: var(--font-size-sm);
        }
        
        .form-group {
          margin-bottom: var(--space-16);
        }
        
        .form-row {
          display: grid;
          grid-template-columns: 1fr 1fr;
          gap: var(--space-16);
        }
        
        @media (max-width: 768px) {
          .form-row {
            grid-template-columns: 1fr;
          }
        }
        
        /* Card component */
        .card {
          background-color: var(--color-surface);
          border-radius: var(--radius-lg);
          border: 1px solid var(--color-card-border);
          box-shadow: var(--shadow-sm);
          overflow: hidden;
          transition: box-shadow var(--duration-normal) var(--ease-standard);
        }
        
        .card__body {
          padding: var(--space-16);
        }
        
        /* Container layout */
        .container {
          width: 100%;
          margin-right: auto;
          margin-left: auto;
          padding-right: var(--space-16);
          padding-left: var(--space-16);
        }
        
        @media (min-width: 1024px) {
          .container {
            max-width: var(--container-lg);
          }
        }
        
        /* Utility classes */
        .flex { display: flex; }
        .flex-col { flex-direction: column; }
        .items-center { align-items: center; }
        .justify-center { justify-content: center; }
        .justify-between { justify-content: space-between; }
        .gap-16 { gap: var(--space-16); }
        .gap-8 { gap: var(--space-8); }
        .text-center { text-align: center; }
        .mb-8 { margin-bottom: var(--space-8); }
        .mb-16 { margin-bottom: var(--space-16); }
        .mb-24 { margin-bottom: var(--space-24); }
        .mt-16 { margin-top: var(--space-16); }
        .mt-24 { margin-top: var(--space-24); }
        .py-24 { padding-top: var(--space-24); padding-bottom: var(--space-24); }
        .hidden { display: none; }
        .block { display: block; }
        
        /* App specific styles */
        .app-header {
          background: var(--color-bg-1);
          padding: var(--space-16) 0;
          text-align: center;
          margin-bottom: var(--space-24);
        }
        
        .welcome-screen {
          text-align: center;
          max-width: 600px;
          margin: 0 auto;
          padding: var(--space-32);
        }
        
        .progress-bar {
          width: 100%;
          height: 4px;
          background: var(--color-secondary);
          border-radius: var(--radius-full);
          overflow: hidden;
          margin-bottom: var(--space-24);
        }
        
        .progress-fill {
          height: 100%;
          background: var(--color-primary);
          transition: width var(--duration-normal) var(--ease-standard);
        }
        
        .step-indicator {
          display: flex;
          justify-content: center;
          gap: var(--space-16);
          margin-bottom: var(--space-24);
        }
        
        .step {
          display: flex;
          align-items: center;
          gap: var(--space-8);
          padding: var(--space-8) var(--space-16);
          border-radius: var(--radius-full);
          background: var(--color-secondary);
          font-size: var(--font-size-sm);
          font-weight: var(--font-weight-medium);
        }
        
        .step.active {
          background: var(--color-primary);
          color: var(--color-btn-primary-text);
        }
        
        .step.completed {
          background: var(--color-success);
          color: var(--color-btn-primary-text);
        }
        
        .form-section {
          max-width: 800px;
          margin: 0 auto;
        }
        
        .experience-item, .education-item {
          border: 1px solid var(--color-border);
          border-radius: var(--radius-base);
          padding: var(--space-16);
          margin-bottom: var(--space-16);
          position: relative;
        }
        
        .remove-btn {
          position: absolute;
          top: var(--space-8);
          right: var(--space-8);
          background: var(--color-error);
          color: white;
          border: none;
          border-radius: var(--radius-sm);
          padding: var(--space-4) var(--space-8);
          font-size: var(--font-size-xs);
          cursor: pointer;
        }
        
        .add-item-btn {
          background: var(--color-bg-3);
          border: 1px dashed var(--color-border);
          color: var(--color-text);
          padding: var(--space-12);
          border-radius: var(--radius-base);
          cursor: pointer;
          width: 100%;
          margin-bottom: var(--space-16);
        }
        
        .skills-grid {
          display: grid;
          grid-template-columns: 1fr 1fr;
          gap: var(--space-16);
        }
        
        .skill-tags {
          display: flex;
          flex-wrap: wrap;
          gap: var(--space-8);
          margin-top: var(--space-8);
        }
        
        .skill-tag {
          background: var(--color-bg-2);
          padding: var(--space-4) var(--space-8);
          border-radius: var(--radius-full);
          font-size: var(--font-size-sm);
          display: flex;
          align-items: center;
          gap: var(--space-4);
        }
        
        .remove-skill {
          background: none;
          border: none;
          color: var(--color-error);
          cursor: pointer;
          font-weight: bold;
        }
        
        .template-selector {
          display: grid;
          grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
          gap: var(--space-16);
          margin: var(--space-16) 0;
        }
        
        .template-option {
          border: 2px solid var(--color-border);
          border-radius: var(--radius-base);
          padding: var(--space-16);
          text-align: center;
          cursor: pointer;
          transition: border-color var(--duration-fast) var(--ease-standard);
        }
        
        .template-option.selected {
          border-color: var(--color-primary);
          background: var(--color-bg-1);
        }
        
        .cv-preview {
          background: white;
          color: black;
          border: 1px solid var(--color-border);
          border-radius: var(--radius-base);
          margin: var(--space-16) 0;
          overflow: hidden;
          box-shadow: var(--shadow-lg);
        }
        
        .navigation-buttons {
          display: flex;
          justify-content: space-between;
          margin-top: var(--space-24);
        }
        
        .error-message {
          color: var(--color-error);
          font-size: var(--font-size-sm);
          margin-top: var(--space-4);
        }
        
        /* CV Templates */
        .cv-template {
          padding: var(--space-24);
          font-family: 'Arial', sans-serif;
          line-height: 1.6;
          max-width: 210mm;
          min-height: 297mm;
          margin: 0 auto;
        }
        
        .cv-header {
          text-align: center;
          margin-bottom: var(--space-24);
          padding-bottom: var(--space-16);
        }
        
        .cv-name {
          font-size: 28px;
          font-weight: bold;
          margin-bottom: var(--space-8);
          color: #2c3e50;
        }
        
        .cv-contact {
          font-size: 14px;
          color: #7f8c8d;
          margin-bottom: var(--space-4);
        }
        
        .cv-section {
          margin-bottom: var(--space-20);
        }
        
        .cv-section-title {
          font-size: 18px;
          font-weight: bold;
          color: #2c3e50;
          border-bottom: 2px solid #3498db;
          padding-bottom: var(--space-4);
          margin-bottom: var(--space-12);
        }
        
        .cv-item {
          margin-bottom: var(--space-12);
        }
        
        .cv-item-header {
          display: flex;
          justify-content: space-between;
          align-items: center;
          margin-bottom: var(--space-4);
        }
        
        .cv-item-title {
          font-weight: bold;
          color: #2c3e50;
        }
        
        .cv-item-date {
          font-size: 14px;
          color: #7f8c8d;
        }
        
        .cv-item-subtitle {
          font-style: italic;
          color: #34495e;
          margin-bottom: var(--space-4);
        }
        
        .cv-responsibilities {
          list-style-type: disc;
          margin-left: var(--space-16);
        }
        
        .cv-responsibilities li {
          margin-bottom: var(--space-2);
        }
        
        .cv-skills {
          display: flex;
          flex-wrap: wrap;
          gap: var(--space-8);
        }
        
        .cv-skill {
          background: #ecf0f1;
          padding: var(--space-4) var(--space-8);
          border-radius: var(--radius-sm);
          font-size: 14px;
        }
        
        /* Modern template */
        .cv-template.modern {
          background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
          color: white;
        }
        
        .cv-template.modern .cv-name {
          color: white;
        }
        
        .cv-template.modern .cv-section-title {
          color: white;
          border-bottom-color: #ffffff;
        }
        
        .cv-template.modern .cv-item-title {
          color: white;
        }
        
        /* Creative template */
        .cv-template.creative {
          background: #f8f9fa;
          border-left: 5px solid #e74c3c;
        }
        
        .cv-template.creative .cv-section-title {
          color: #e74c3c;
          border-bottom-color: #e74c3c;
        }
        
        .cv-template.creative .cv-name {
          color: #e74c3c;
        }
        
        /* Print styles */
        @media print {
          body {
            background: white;
          }
          
          .app-header, .navigation-buttons, .step-indicator, .progress-bar {
            display: none !important;
          }
          
          .cv-preview {
            border: none;
            box-shadow: none;
          }
        }
        
        @font-face {
          font-family: 'FKGroteskNeue';
          src: url('https://r2cdn.perplexity.ai/fonts/FKGroteskNeue.woff2') format('woff2');
        }
    </style>
</head>
<body>
    <div class="app-header">
        <h1>AI CV Maker</h1>
        <p>Create your professional CV in minutes</p>
    </div>

    <div class="container">
        <!-- Welcome Screen -->
        <div id="welcome-screen" class="welcome-screen">
            <h2>Welcome to AI CV Maker</h2>
            <p class="mb-24">Create a professional CV that stands out. Our AI-powered tool will guide you through the process step by step.</p>
            <button class="btn btn--primary btn--lg" onclick="startCV()">Start Creating CV</button>
        </div>

        <!-- Progress Bar -->
        <div id="progress-container" class="hidden">
            <div class="progress-bar">
                <div id="progress-fill" class="progress-fill" style="width: 0%"></div>
            </div>
            
            <!-- Step Indicator -->
            <div class="step-indicator">
                <div class="step active" data-step="1">
                    <span>1</span> Personal Info
                </div>
                <div class="step" data-step="2">
                    <span>2</span> Experience
                </div>
                <div class="step" data-step="3">
                    <span>3</span> Education
                </div>
                <div class="step" data-step="4">
                    <span>4</span> Skills
                </div>
                <div class="step" data-step="5">
                    <span>5</span> Review
                </div>
            </div>
        </div>

        <!-- Form Sections -->
        <div id="form-container" class="hidden">
            <!-- Personal Information -->
            <div id="step-1" class="form-section">
                <div class="card">
                    <div class="card__body">
                        <h3 class="mb-16">Personal Information</h3>
                        
                        <div class="form-row">
                            <div class="form-group">
                                <label class="form-label" for="fullName">Full Name *</label>
                                <input type="text" id="fullName" class="form-control" placeholder="John Smith" required>
                                <div class="error-message" id="fullName-error"></div>
                            </div>
                            <div class="form-group">
                                <label class="form-label" for="email">Email Address *</label>
                                <input type="email" id="email" class="form-control" placeholder="john.smith@email.com" required>
                                <div class="error-message" id="email-error"></div>
                            </div>
                        </div>
                        
                        <div class="form-row">
                            <div class="form-group">
                                <label class="form-label" for="phone">Phone Number *</label>
                                <input type="tel" id="phone" class="form-control" placeholder="+1 (555) 123-4567" required>
                                <div class="error-message" id="phone-error"></div>
                            </div>
                            <div class="form-group">
                                <label class="form-label" for="linkedin">LinkedIn Profile</label>
                                <input type="url" id="linkedin" class="form-control" placeholder="linkedin.com/in/johnsmith">
                            </div>
                        </div>
                        
                        <div class="form-group">
                            <label class="form-label" for="address">Address</label>
                            <input type="text" id="address" class="form-control" placeholder="123 Main Street, City, State 12345">
                        </div>
                        
                        <div class="form-group">
                            <label class="form-label" for="summary">Professional Summary</label>
                            <textarea id="summary" class="form-control" rows="4" placeholder="Brief overview of your professional background and career objectives..."></textarea>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Work Experience -->
            <div id="step-2" class="form-section hidden">
                <div class="card">
                    <div class="card__body">
                        <h3 class="mb-16">Work Experience</h3>
                        
                        <div id="experience-container">
                            <!-- Experience items will be added dynamically -->
                        </div>
                        
                        <button type="button" class="add-item-btn" onclick="addExperience()">
                            + Add Work Experience
                        </button>
                    </div>
                </div>
            </div>

            <!-- Education -->
            <div id="step-3" class="form-section hidden">
                <div class="card">
                    <div class="card__body">
                        <h3 class="mb-16">Education</h3>
                        
                        <div id="education-container">
                            <!-- Education items will be added dynamically -->
                        </div>
                        
                        <button type="button" class="add-item-btn" onclick="addEducation()">
                            + Add Education
                        </button>
                    </div>
                </div>
            </div>

            <!-- Skills -->
            <div id="step-4" class="form-section hidden">
                <div class="card">
                    <div class="card__body">
                        <h3 class="mb-16">Skills &amp; Additional Information</h3>
                        
                        <div class="skills-grid">
                            <div class="form-group">
                                <label class="form-label" for="technical-skills">Technical Skills</label>
                                <input type="text" id="technical-skills" class="form-control" placeholder="JavaScript, React, Python...">
                                <div class="skill-tags" id="technical-skills-tags"></div>
                            </div>
                            
                            <div class="form-group">
                                <label class="form-label" for="soft-skills">Soft Skills</label>
                                <input type="text" id="soft-skills" class="form-control" placeholder="Leadership, Communication, Problem Solving...">
                                <div class="skill-tags" id="soft-skills-tags"></div>
                            </div>
                        </div>
                        
                        <div class="form-group">
                            <label class="form-label" for="languages">Languages</label>
                            <textarea id="languages" class="form-control" rows="2" placeholder="English (Native), Spanish (Intermediate)..."></textarea>
                        </div>
                        
                        <div class="form-group">
                            <label class="form-label" for="certifications">Certifications &amp; Awards</label>
                            <textarea id="certifications" class="form-control" rows="3" placeholder="List your certifications, awards, and achievements..."></textarea>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Review & Generate -->
            <div id="step-5" class="form-section hidden">
                <div class="card">
                    <div class="card__body">
                        <h3 class="mb-16">Review &amp; Generate CV</h3>
                        
                        <h4 class="mb-8">Choose a Template</h4>
                        <div class="template-selector">
                            <div class="template-option selected" data-template="professional">
                                <h5>Professional</h5>
                                <p>Clean and traditional design</p>
                            </div>
                            <div class="template-option" data-template="modern">
                                <h5>Modern</h5>
                                <p>Contemporary with gradient background</p>
                            </div>
                            <div class="template-option" data-template="creative">
                                <h5>Creative</h5>
                                <p>Eye-catching design with color accents</p>
                            </div>
                        </div>
                        
                        <div class="cv-preview" id="cv-preview">
                            <!-- CV preview will be generated here -->
                        </div>
                        
                        <div class="flex gap-16 mt-16">
                            <button class="btn btn--primary" onclick="downloadCV()">Download CV</button>
                            <button class="btn btn--outline" onclick="printCV()">Print CV</button>
                            <button class="btn btn--secondary" onclick="loadSampleData()">Load Sample Data</button>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- Navigation -->
        <div id="navigation" class="navigation-buttons hidden">
            <button id="prev-btn" class="btn btn--outline" onclick="previousStep()" disabled>Previous</button>
            <button id="next-btn" class="btn btn--primary" onclick="nextStep()">Next</button>
        </div>
    </div>

    <script>
        // Application state
        let currentStep = 1;
        let cvData = {
            personal: {},
            experience: [],
            education: [],
            skills: {
                technical: [],
                soft: []
            },
            languages: '',
            certifications: '',
            selectedTemplate: 'professional'
        };

        // Initialize the application
        function startCV() {
            document.getElementById('welcome-screen').classList.add('hidden');
            document.getElementById('progress-container').classList.remove('hidden');
            document.getElementById('form-container').classList.remove('hidden');
            document.getElementById('navigation').classList.remove('hidden');
            
            updateProgress();
            loadData();
        }

        // Navigation functions
        function nextStep() {
            if (validateCurrentStep()) {
                saveCurrentStepData();
                
                if (currentStep < 5) {
                    currentStep++;
                    showStep(currentStep);
                    updateProgress();
                    updateStepIndicators();
                    
                    if (currentStep === 5) {
                        generateCV();
                    }
                }
            }
        }

        function previousStep() {
            if (currentStep > 1) {
                saveCurrentStepData();
                currentStep--;
                showStep(currentStep);
                updateProgress();
                updateStepIndicators();
            }
        }

        function showStep(step) {
            // Hide all steps
            for (let i = 1; i <= 5; i++) {
                document.getElementById(`step-${i}`).classList.add('hidden');
            }
            
            // Show current step
            document.getElementById(`step-${step}`).classList.remove('hidden');
            
            // Update navigation buttons
            document.getElementById('prev-btn').disabled = (step === 1);
            document.getElementById('next-btn').textContent = (step === 5) ? 'Generate CV' : 'Next';
        }

        function updateProgress() {
            const progress = (currentStep / 5) * 100;
            document.getElementById('progress-fill').style.width = `${progress}%`;
        }

        function updateStepIndicators() {
            const steps = document.querySelectorAll('.step');
            steps.forEach((step, index) => {
                const stepNumber = index + 1;
                step.classList.remove('active', 'completed');
                
                if (stepNumber === currentStep) {
                    step.classList.add('active');
                } else if (stepNumber < currentStep) {
                    step.classList.add('completed');
                }
            });
        }

        // Validation functions
        function validateCurrentStep() {
            clearErrors();
            
            if (currentStep === 1) {
                return validatePersonalInfo();
            }
            
            return true;
        }

        function validatePersonalInfo() {
            let isValid = true;
            
            const fullName = document.getElementById('fullName').value.trim();
            if (!fullName) {
                showError('fullName', 'Full name is required');
                isValid = false;
            }
            
            const email = document.getElementById('email').value.trim();
            if (!email) {
                showError('email', 'Email is required');
                isValid = false;
            } else if (!isValidEmail(email)) {
                showError('email', 'Please enter a valid email address');
                isValid = false;
            }
            
            const phone = document.getElementById('phone').value.trim();
            if (!phone) {
                showError('phone', 'Phone number is required');
                isValid = false;
            }
            
            return isValid;
        }

        function isValidEmail(email) {
            const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
            return emailRegex.test(email);
        }

        function showError(fieldId, message) {
            const errorElement = document.getElementById(`${fieldId}-error`);
            if (errorElement) {
                errorElement.textContent = message;
            }
        }

        function clearErrors() {
            const errorElements = document.querySelectorAll('.error-message');
            errorElements.forEach(element => {
                element.textContent = '';
            });
        }

        // Data management
        function saveCurrentStepData() {
            if (currentStep === 1) {
                savePersonalInfo();
            } else if (currentStep === 2) {
                saveExperience();
            } else if (currentStep === 3) {
                saveEducation();
            } else if (currentStep === 4) {
                saveSkills();
            }
        }

        function savePersonalInfo() {
            cvData.personal = {
                fullName: document.getElementById('fullName').value.trim(),
                email: document.getElementById('email').value.trim(),
                phone: document.getElementById('phone').value.trim(),
                linkedin: document.getElementById('linkedin').value.trim(),
                address: document.getElementById('address').value.trim(),
                summary: document.getElementById('summary').value.trim()
            };
        }

        function saveExperience() {
            const experienceItems = document.querySelectorAll('.experience-item');
            cvData.experience = [];
            
            experienceItems.forEach(item => {
                const company = item.querySelector('.exp-company').value.trim();
                const position = item.querySelector('.exp-position').value.trim();
                const startDate = item.querySelector('.exp-start').value;
                const endDate = item.querySelector('.exp-end').value;
                const responsibilities = item.querySelector('.exp-responsibilities').value.trim();
                
                if (company || position) {
                    cvData.experience.push({
                        company,
                        position,
                        startDate,
                        endDate,
                        responsibilities: responsibilities.split('\n').filter(r => r.trim())
                    });
                }
            });
        }

        function saveEducation() {
            const educationItems = document.querySelectorAll('.education-item');
            cvData.education = [];
            
            educationItems.forEach(item => {
                const school = item.querySelector('.edu-school').value.trim();
                const degree = item.querySelector('.edu-degree').value.trim();
                const startDate = item.querySelector('.edu-start').value;
                const endDate = item.querySelector('.edu-end').value;
                const gpa = item.querySelector('.edu-gpa').value.trim();
                
                if (school || degree) {
                    cvData.education.push({
                        school,
                        degree,
                        startDate,
                        endDate,
                        gpa
                    });
                }
            });
        }

        function saveSkills() {
            cvData.languages = document.getElementById('languages').value.trim();
            cvData.certifications = document.getElementById('certifications').value.trim();
        }

        function loadData() {
            // Auto-save as user types
            const inputs = document.querySelectorAll('input, textarea');
            inputs.forEach(input => {
                input.addEventListener('input', () => {
                    saveCurrentStepData();
                });
            });
        }

        // Experience management
        function addExperience() {
            const container = document.getElementById('experience-container');
            const experienceItem = document.createElement('div');
            experienceItem.className = 'experience-item';
            
            experienceItem.innerHTML = `
                <button type="button" class="remove-btn" onclick="removeExperience(this)">×</button>
                
                <div class="form-row">
                    <div class="form-group">
                        <label class="form-label">Company Name</label>
                        <input type="text" class="form-control exp-company" placeholder="Tech Solutions Inc.">
                    </div>
                    <div class="form-group">
                        <label class="form-label">Position</label>
                        <input type="text" class="form-control exp-position" placeholder="Software Developer">
                    </div>
                </div>
                
                <div class="form-row">
                    <div class="form-group">
                        <label class="form-label">Start Date</label>
                        <input type="month" class="form-control exp-start">
                    </div>
                    <div class="form-group">
                        <label class="form-label">End Date (Leave empty if current)</label>
                        <input type="month" class="form-control exp-end">
                    </div>
                </div>
                
                <div class="form-group">
                    <label class="form-label">Key Responsibilities (one per line)</label>
                    <textarea class="form-control exp-responsibilities" rows="4" placeholder="• Developed web applications using React and Node.js\n• Collaborated with cross-functional teams\n• Improved application performance by 30%"></textarea>
                </div>
            `;
            
            container.appendChild(experienceItem);
        }

        function removeExperience(button) {
            button.parentElement.remove();
        }

        // Education management
        function addEducation() {
            const container = document.getElementById('education-container');
            const educationItem = document.createElement('div');
            educationItem.className = 'education-item';
            
            educationItem.innerHTML = `
                <button type="button" class="remove-btn" onclick="removeEducation(this)">×</button>
                
                <div class="form-row">
                    <div class="form-group">
                        <label class="form-label">School/University</label>
                        <input type="text" class="form-control edu-school" placeholder="University of Technology">
                    </div>
                    <div class="form-group">
                        <label class="form-label">Degree</label>
                        <input type="text" class="form-control edu-degree" placeholder="Bachelor of Computer Science">
                    </div>
                </div>
                
                <div class="form-row">
                    <div class="form-group">
                        <label class="form-label">Start Date</label>
                        <input type="month" class="form-control edu-start">
                    </div>
                    <div class="form-group">
                        <label class="form-label">End Date</label>
                        <input type="month" class="form-control edu-end">
                    </div>
                </div>
                
                <div class="form-group">
                    <label class="form-label">GPA (Optional)</label>
                    <input type="text" class="form-control edu-gpa" placeholder="3.7">
                </div>
            `;
            
            container.appendChild(educationItem);
        }

        function removeEducation(button) {
            button.parentElement.remove();
        }

        // Skills management
        function setupSkillsInput() {
            const technicalSkillsInput = document.getElementById('technical-skills');
            const softSkillsInput = document.getElementById('soft-skills');
            
            technicalSkillsInput.addEventListener('keypress', (e) => {
                if (e.key === 'Enter' || e.key === ',') {
                    e.preventDefault();
                    addSkill('technical', technicalSkillsInput.value.trim());
                    technicalSkillsInput.value = '';
                }
            });
            
            softSkillsInput.addEventListener('keypress', (e) => {
                if (e.key === 'Enter' || e.key === ',') {
                    e.preventDefault();
                    addSkill('soft', softSkillsInput.value.trim());
                    softSkillsInput.value = '';
                }
            });
        }

        function addSkill(type, skill) {
            if (!skill) return;
            
            if (!cvData.skills[type].includes(skill)) {
                cvData.skills[type].push(skill);
                renderSkillTags(type);
            }
        }

        function removeSkill(type, skill) {
            const index = cvData.skills[type].indexOf(skill);
            if (index > -1) {
                cvData.skills[type].splice(index, 1);
                renderSkillTags(type);
            }
        }

        function renderSkillTags(type) {
            const container = document.getElementById(`${type}-skills-tags`);
            container.innerHTML = '';
            
            cvData.skills[type].forEach(skill => {
                const tag = document.createElement('div');
                tag.className = 'skill-tag';
                tag.innerHTML = `
                    ${skill}
                    <button type="button" class="remove-skill" onclick="removeSkill('${type}', '${skill}')">&times;</button>
                `;
                container.appendChild(tag);
            });
        }

        // Template selection
        function setupTemplateSelection() {
            const templateOptions = document.querySelectorAll('.template-option');
            
            templateOptions.forEach(option => {
                option.addEventListener('click', () => {
                    templateOptions.forEach(opt => opt.classList.remove('selected'));
                    option.classList.add('selected');
                    cvData.selectedTemplate = option.dataset.template;
                    generateCV();
                });
            });
        }

        // CV Generation
        function generateCV() {
            saveCurrentStepData();
            
            const preview = document.getElementById('cv-preview');
            const template = cvData.selectedTemplate;
            
            let html = `<div class="cv-template ${template}">`;
            
            // Header
            html += `
                <div class="cv-header">
                    <div class="cv-name">${cvData.personal.fullName || 'Your Name'}</div>
                    <div class="cv-contact">${cvData.personal.email || 'your.email@example.com'}</div>
                    <div class="cv-contact">${cvData.personal.phone || 'Your Phone'}</div>
                    ${cvData.personal.address ? `<div class="cv-contact">${cvData.personal.address}</div>` : ''}
                    ${cvData.personal.linkedin ? `<div class="cv-contact">${cvData.personal.linkedin}</div>` : ''}
                </div>
            `;
            
            // Professional Summary
            if (cvData.personal.summary) {
                html += `
                    <div class="cv-section">
                        <div class="cv-section-title">Professional Summary</div>
                        <p>${cvData.personal.summary}</p>
                    </div>
                `;
            }
            
            // Work Experience
            if (cvData.experience.length > 0) {
                html += `<div class="cv-section"><div class="cv-section-title">Work Experience</div>`;
                
                cvData.experience.forEach(exp => {
                    const startDate = exp.startDate ? formatDate(exp.startDate) : '';
                    const endDate = exp.endDate ? formatDate(exp.endDate) : 'Present';
                    const dateRange = startDate && endDate ? `${startDate} - ${endDate}` : '';
                    
                    html += `
                        <div class="cv-item">
                            <div class="cv-item-header">
                                <div class="cv-item-title">${exp.position}</div>
                                <div class="cv-item-date">${dateRange}</div>
                            </div>
                            <div class="cv-item-subtitle">${exp.company}</div>
                    `;
                    
                    if (exp.responsibilities && exp.responsibilities.length > 0) {
                        html += `<ul class="cv-responsibilities">`;
                        exp.responsibilities.forEach(resp => {
                            if (resp.trim()) {
                                html += `<li>${resp.replace(/^[•\-\*]\s*/, '')}</li>`;
                            }
                        });
                        html += `</ul>`;
                    }
                    
                    html += `</div>`;
                });
                
                html += `</div>`;
            }
            
            // Education
            if (cvData.education.length > 0) {
                html += `<div class="cv-section"><div class="cv-section-title">Education</div>`;
                
                cvData.education.forEach(edu => {
                    const startDate = edu.startDate ? formatDate(edu.startDate) : '';
                    const endDate = edu.endDate ? formatDate(edu.endDate) : '';
                    const dateRange = startDate && endDate ? `${startDate} - ${endDate}` : '';
                    
                    html += `
                        <div class="cv-item">
                            <div class="cv-item-header">
                                <div class="cv-item-title">${edu.degree}</div>
                                <div class="cv-item-date">${dateRange}</div>
                            </div>
                            <div class="cv-item-subtitle">${edu.school}</div>
                            ${edu.gpa ? `<p>GPA: ${edu.gpa}</p>` : ''}
                        </div>
                    `;
                });
                
                html += `</div>`;
            }
            
            // Skills
            if (cvData.skills.technical.length > 0 || cvData.skills.soft.length > 0) {
                html += `<div class="cv-section"><div class="cv-section-title">Skills</div>`;
                
                if (cvData.skills.technical.length > 0) {
                    html += `
                        <div class="cv-item">
                            <div class="cv-item-title">Technical Skills</div>
                            <div class="cv-skills">
                    `;
                    cvData.skills.technical.forEach(skill => {
                        html += `<span class="cv-skill">${skill}</span>`;
                    });
                    html += `</div></div>`;
                }
                
                if (cvData.skills.soft.length > 0) {
                    html += `
                        <div class="cv-item">
                            <div class="cv-item-title">Soft Skills</div>
                            <div class="cv-skills">
                    `;
                    cvData.skills.soft.forEach(skill => {
                        html += `<span class="cv-skill">${skill}</span>`;
                    });
                    html += `</div></div>`;
                }
                
                html += `</div>`;
            }
            
            // Languages
            if (cvData.languages) {
                html += `
                    <div class="cv-section">
                        <div class="cv-section-title">Languages</div>
                        <p>${cvData.languages}</p>
                    </div>
                `;
            }
            
            // Certifications
            if (cvData.certifications) {
                html += `
                    <div class="cv-section">
                        <div class="cv-section-title">Certifications &amp; Awards</div>
                        <p>${cvData.certifications}</p>
                    </div>
                `;
            }
            
            html += `</div>`;
            preview.innerHTML = html;
        }

        function formatDate(dateString) {
            if (!dateString) return '';
            const date = new Date(dateString + '-01');
            return date.toLocaleDateString('en-US', { year: 'numeric', month: 'long' });
        }

        // Download and Print
        function downloadCV() {
            const cvContent = document.getElementById('cv-preview').innerHTML;
            const fullHTML = `
                <!DOCTYPE html>
                <html>
                <head>
                    <meta charset="UTF-8">
                    <title>${cvData.personal.fullName || 'CV'}</title>
                    <style>
                        body { font-family: Arial, sans-serif; margin: 0; padding: 20px; }
                        ${document.querySelector('style').textContent}
                    </style>
                </head>
                <body>
                    ${cvContent}
                </body>
                </html>
            `;
            
            const blob = new Blob([fullHTML], { type: 'text/html' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = `${cvData.personal.fullName || 'CV'}.html`;
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            URL.revokeObjectURL(url);
        }

        function printCV() {
            window.print();
        }

        // Load sample data
        function loadSampleData() {
            // Personal Info
            document.getElementById('fullName').value = 'John Smith';
            document.getElementById('email').value = 'john.smith@email.com';
            document.getElementById('phone').value = '+1 (555) 123-4567';
            document.getElementById('address').value = '123 Main Street, City, State 12345';
            document.getElementById('linkedin').value = 'linkedin.com/in/johnsmith';
            document.getElementById('summary').value = 'Experienced software developer with 5+ years of experience in web development, specializing in React and Node.js. Passionate about creating efficient, scalable applications and collaborating with cross-functional teams to deliver high-quality solutions.';
            
            // Add sample experience
            addExperience();
            const expItems = document.querySelectorAll('.experience-item');
            if (expItems.length > 0) {
                const firstExp = expItems[0];
                firstExp.querySelector('.exp-company').value = 'Tech Solutions Inc.';
                firstExp.querySelector('.exp-position').value = 'Software Developer';
                firstExp.querySelector('.exp-start').value = '2020-01';
                firstExp.querySelector('.exp-end').value = '2023-12';
                firstExp.querySelector('.exp-responsibilities').value = 'Developed web applications using React and Node.js\nCollaborated with cross-functional teams to deliver projects\nImproved application performance by 30%';
            }
            
            addExperience();
            if (expItems.length > 1 || document.querySelectorAll('.experience-item').length > 1) {
                const secondExp = document.querySelectorAll('.experience-item')[1];
                secondExp.querySelector('.exp-company').value = 'StartupXYZ';
                secondExp.querySelector('.exp-position').value = 'Junior Developer';
                secondExp.querySelector('.exp-start').value = '2018-06';
                secondExp.querySelector('.exp-end').value = '2019-12';
                secondExp.querySelector('.exp-responsibilities').value = 'Built responsive websites using HTML, CSS, and JavaScript\nParticipated in agile development processes';
            }
            
            // Add sample education
            addEducation();
            const eduItems = document.querySelectorAll('.education-item');
            if (eduItems.length > 0) {
                const firstEdu = eduItems[0];
                firstEdu.querySelector('.edu-school').value = 'University of Technology';
                firstEdu.querySelector('.edu-degree').value = 'Bachelor of Computer Science';
                firstEdu.querySelector('.edu-start').value = '2014-09';
                firstEdu.querySelector('.edu-end').value = '2018-05';
                firstEdu.querySelector('.edu-gpa').value = '3.7';
            }
            
            // Add sample skills
            cvData.skills.technical = ['JavaScript', 'React', 'Node.js', 'Python', 'SQL', 'Git'];
            cvData.skills.soft = ['Problem Solving', 'Team Collaboration', 'Communication', 'Time Management'];
            renderSkillTags('technical');
            renderSkillTags('soft');
            
            // Add sample additional info
            document.getElementById('languages').value = 'English (Native), Spanish (Intermediate)';
            document.getElementById('certifications').value = 'AWS Certified Developer Associate (2023)\nAgile Development Certification (2022)';
            
            saveCurrentStepData();
            
            if (currentStep === 5) {
                generateCV();
            }
        }

        // Initialize the application
        document.addEventListener('DOMContentLoaded', () => {
            setupSkillsInput();
            setupTemplateSelection();
            
            // Add one experience and education item by default when user reaches those steps
            setTimeout(() => {
                if (document.getElementById('experience-container').children.length === 0) {
                    addExperience();
                }
                if (document.getElementById('education-container').children.length === 0) {
                    addEducation();
                }
            }, 100);
        });
    </script>
</body>
</html>
