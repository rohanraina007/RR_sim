<!doctype html>
<html lang="en">

<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>RR SIMULATION</title>
  <meta name="description" content="RR SIMULATION - interactive simulations" />
  <style>
    :root {
      --bg: #f8fafc;
      --card: #ffffff;
      --muted: #6b7280;
      --primary: #0369a1;
      --accent: #059669;
      --border: #e6eef6;
      --text: #0f172a;
      --shadow: 0 8px 28px rgba(15, 23, 42, 0.06);
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    }

    /* Dark Mode Variables */
    body.dark-mode {
      --bg: #0f172a;
      --card: #1e293b;
      --muted: #94a3b8;
      --primary: #0ea5e9;
      --accent: #10b981;
      --border: #334155;
      --text: #f1f5f9;
      --shadow: 0 8px 28px rgba(0, 0, 0, 0.3);
    }

    * {
      box-sizing: border-box
    }

    html,
    body,
    #app {
      height: 100%
    }

    body {
      margin: 0;
      background: url('images/flowers-bg.jpg') no-repeat center center fixed, linear-gradient(135deg, #f8fafc 60%, #e0f2fe 100%);
      background-size: cover;
      color: var(--text);
      line-height: 1.4;
      font-size: 15px;
      position: relative;
      min-height: 100vh;
      transition: background 0.3s ease, color 0.3s ease;
    }

    body.dark-mode {
      background: linear-gradient(135deg, #0f172a 60%, #1e293b 100%);
    }

    /* Overlay for readability */
    body::before {
      content: "";
      position: fixed;
      top: 0;
      left: 0;
      right: 0;
      bottom: 0;
      background: rgba(255, 255, 255, 0.7);
      z-index: 0;
      pointer-events: none;
      transition: background 0.3s ease;
    }

    body.dark-mode::before {
      background: rgba(15, 23, 42, 0.3);
    }

    #app,
    header,
    main,
    footer {
      position: relative;
      z-index: 1;
    }

    a {
      color: inherit
    }

    img {
      max-width: 100%;
      display: block
    }

    header {
      background: #fff;
      box-shadow: 0 1px 0 rgba(2, 6, 23, 0.06);
      position: sticky;
      top: 0;
      z-index: 40
    }

    .container {
      max-width: 1100px;
      margin: 0 auto;
      padding: 16px 20px;
      display: flex;
      align-items: center;
      gap: 16px;
      justify-content: space-between
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 12px
    }

    .logo {
      height: 70px;
      width: 70px;
      border-radius: 50%;
      display: grid;
      place-items: center;
      background: linear-gradient(135deg, #0369a1, #059669);
      color: #fff;
      font-weight: 800;
      font-size: 24px;
      box-shadow: var(--shadow)
    }

    .brand h1 {
      margin: 0;
      font-size: 18px
    }

    .brand p {
      margin: 0;
      color: var(--muted);
      font-size: 12px
    }

    .search-wrap {
      flex: 1;
      max-width: 560px;
      margin: 0 18px
    }

    .search {
      display: flex;
      align-items: center;
      background: #fff;
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 10px 14px;
      gap: 12px;
      box-shadow: 0 2px 6px rgba(2, 6, 23, 0.03)
    }

    .search input {
      border: 0;
      outline: 0;
      font-size: 16px;
      flex: 1;
      padding: 8px 6px
    }

    .search-btn {
      background: var(--primary);
      border: 0;
      color: #fff;
      padding: 8px 12px;
      border-radius: 8px;
      cursor: pointer;
      display: flex;
      align-items: center;
      gap: 8px
    }

    .actions {
      display: flex;
      gap: 10px;
      align-items: center
    }

    .filter-btn {
      background: transparent;
      border: 1px solid var(--border);
      padding: 12px 10px;
      border-radius: 8px;
      cursor: pointer;
      font-weight: 600
    }

    .filter-btn[aria-pressed="true"] {
      background: var(--primary);
      color: #fff;
      border-color: transparent
    }

    .hidden {
      display: none
    }

    main {
      max-width: 1100px;
      margin: 20px auto;
      padding: 0 20px 60px
    }

    .categories {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-bottom: 14px
    }

    .chip {
      padding: 8px 12px;
      border-radius: 999px;
      background: #fff;
      border: 1px solid var(--border);
      cursor: pointer;
      font-size: 13px;
      transition: all .15s ease
    }

    .chip.active {
      background: var(--primary);
      color: #fff;
      box-shadow: var(--shadow);
      border-color: transparent
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(1, 1fr);
      gap: 18px
    }

    @media(min-width:640px) {
      .grid {
        grid-template-columns: repeat(2, 1fr)
      }
    }

    @media(min-width:1000px) {
      .grid {
        grid-template-columns: repeat(3, 1fr)
      }
    }

    @media(max-width:720px) {
      .container {
        flex-direction: column;
        align-items: stretch
      }

      .search-wrap {
        margin: 0;
        max-width: none
      }

      .brand {
        justify-content: center
      }

      .actions {
        justify-content: center
      }
    }

    .card {
      background: var(--card);
      border-radius: 14px;
      overflow: hidden;
      border: 1px solid var(--border);
      box-shadow: var(--shadow);
      display: flex;
      flex-direction: column;
      transition: transform .15s ease, box-shadow .15s ease
    }

    .card:hover {
      transform: translateY(-6px)
    }

    .thumb {
      height: 180px;
      background: #e2e8f0;
      display: block;
      object-fit: cover;
      width: 100%
    }

    .card-body {
      padding: 14px;
      flex: 1;
      display: flex;
      flex-direction: column;
      gap: 10px
    }

    .meta {
      color: var(--muted);
      font-size: 13px
    }

    .card-foot {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-top: auto;
      gap: 8px;
      flex-wrap: wrap
    }

    .tag {
      font-size: 12px;
      padding: 6px 8px;
      border-radius: 999px;
      background: #f8fafc;
      border: 1px solid var(--border)
    }

    .open-link {
      color: inherit;
      font-size: 13px;
      text-decoration: underline
    }

    .github-link {
      background: #ef4444;
      color: #fff;
      padding: 6px 8px;
      border-radius: 8px;
      text-decoration: none;
      font-size: 13px
    }

    .empty {
      background: var(--card);
      padding: 18px;
      border-radius: 12px;
      border: 1px solid var(--border);
      text-align: center;
      color: var(--muted)
    }

    footer {
      max-width: 1100px;
      margin: 22px auto;
      padding: 18px 20px;
      background: #000;
      color: #fff;
      display: flex;
      justify-content: space-between;
      gap: 12px;
      flex-wrap: wrap
    }

    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(2, 6, 23, 0.55);
      display: grid;
      place-items: center;
      z-index: 80
    }

    .modal {
      width: 95%;
      max-width: 1100px;
      height: 80vh;
      background: #fff;
      border-radius: 14px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      box-shadow: 0 20px 40px rgba(2, 6, 23, 0.3)
    }

    .modal .modal-head {
      padding: 12px 16px;
      border-bottom: 1px solid var(--border);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px
    }

    .modal .modal-body {
      flex: 1;
      background: #0f172a08;
      display: flex
    }

    .modal iframe {
      border: 0;
      width: 100%;
      height: 100%
    }

    .muted {
      color: var(--muted)
    }

    /* Login Page Styles */
    .login-page {
      position: fixed;
      inset: 0;
      background: url('images/flowers-bg.jpg') no-repeat center center fixed, linear-gradient(135deg, #f8fafc 60%, #e0f2fe 100%);
      background-size: cover;
      display: flex;
      align-items: center;
      justify-content: center;
      z-index: 100;
    }

    .login-page::before {
      content: "";
      position: absolute;
      inset: 0;
      background: rgba(255, 255, 255, 0.7);
      z-index: 0;
    }

    .login-container {
      position: relative;
      z-index: 1;
      background: #fff;
      border-radius: 16px;
      box-shadow: 0 20px 60px rgba(15, 23, 42, 0.1);
      width: 95%;
      max-width: 420px;
      padding: 40px;
    }

    .login-header {
      display: flex;
      flex-direction: column;
      align-items: center;
      margin-bottom: 30px;
      gap: 12px;
    }

    .login-logo {
      height: 60px;
      width: 60px;
      border-radius: 50%;
      display: grid;
      place-items: center;
      background: linear-gradient(135deg, #0369a1, #059669);
      color: #fff;
      font-weight: 800;
      font-size: 28px;
    }

    .login-header h2 {
      margin: 0;
      font-size: 24px;
      color: var(--text);
    }

    .login-header p {
      margin: 0;
      color: var(--muted);
      font-size: 14px;
    }

    .login-form {
      display: flex;
      flex-direction: column;
      gap: 16px;
    }

    .form-group {
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .form-group label {
      font-weight: 600;
      font-size: 14px;
      color: var(--text);
    }

    .form-group input {
      padding: 12px 14px;
      border: 1px solid var(--border);
      border-radius: 8px;
      font-size: 15px;
      font-family: inherit;
      transition: border-color 0.2s;
    }

    .form-group input:focus {
      outline: 0;
      border-color: var(--primary);
      box-shadow: 0 0 0 3px rgba(3, 105, 161, 0.1);
    }

    .form-checkbox {
      display: flex;
      align-items: center;
      gap: 8px;
      font-size: 14px;
    }

    .form-checkbox input[type="checkbox"] {
      width: 18px;
      height: 18px;
      cursor: pointer;
    }

    .login-btn {
      background: var(--primary);
      color: #fff;
      border: 0;
      padding: 12px 16px;
      border-radius: 8px;
      font-weight: 600;
      font-size: 15px;
      cursor: pointer;
      transition: background 0.2s;
    }

    .login-btn:hover {
      background: #0c5aa0;
    }

    .login-divider {
      display: flex;
      align-items: center;
      gap: 12px;
      color: var(--muted);
      font-size: 14px;
      margin: 8px 0;
    }

    .login-divider::before,
    .login-divider::after {
      content: "";
      flex: 1;
      height: 1px;
      background: var(--border);
    }

    .toggle-form {
      text-align: center;
      font-size: 14px;
      color: var(--muted);
    }

    .toggle-form button {
      background: none;
      border: 0;
      color: var(--primary);
      font-weight: 600;
      cursor: pointer;
      text-decoration: underline;
    }

    .toggle-form button:hover {
      color: #0c5aa0;
    }

    .error-msg {
      color: #dc2626;
      font-size: 13px;
      padding: 10px;
      background: #fee2e2;
      border-radius: 6px;
      display: none;
    }

    .error-msg.show {
      display: block;
    }

    .user-menu {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .user-avatar {
      width: 36px;
      height: 36px;
      border-radius: 50%;
      background: linear-gradient(135deg, #0369a1, #059669);
      color: #fff;
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 600;
      font-size: 14px;
      cursor: pointer;
      position: relative;
    }

    .user-dropdown {
      position: absolute;
      top: 100%;
      right: 0;
      background: #fff;
      border: 1px solid var(--border);
      border-radius: 8px;
      box-shadow: var(--shadow);
      min-width: 150px;
      display: none;
      z-index: 50;
      margin-top: 8px;
    }

    .user-dropdown.show {
      display: block;
    }

    .user-dropdown button {
      display: block;
      width: 100%;
      text-align: left;
      padding: 12px 14px;
      border: 0;
      background: none;
      cursor: pointer;
      font-size: 14px;
      color: var(--text);
      transition: background 0.2s;
    }

    .user-dropdown button:first-child {
      border-radius: 8px 8px 0 0;
    }

    .user-dropdown button:last-child {
      border-radius: 0 0 8px 8px;
    }

    .user-dropdown button:hover {
      background: #f8fafc;
    }

    .logout-btn {
      color: #dc2626 !important;
    }

    .dashboard-content {
      display: none;
    }

    .dashboard-content.visible {
      display: block;
    }

    header.hidden {
      display: none;
    }

    /* Forgot Password Styles */
    .forgot-password-link {
      text-align: right;
      font-size: 13px;
      margin-bottom: 8px;
    }

    .forgot-password-link a {
      color: var(--primary);
      text-decoration: none;
      cursor: pointer;
    }

    .forgot-password-link a:hover {
      text-decoration: underline;
      color: #0c5aa0;
    }

    .success-msg {
      color: #059669;
      font-size: 13px;
      padding: 10px;
      background: #d1fae5;
      border-radius: 6px;
      display: none;
      margin-bottom: 10px;
    }

    .success-msg.show {
      display: block;
    }

    .info-text {
      font-size: 13px;
      color: var(--muted);
      margin-bottom: 16px;
      text-align: center;
    }

    .code-input-group {
      display: flex;
      gap: 8px;
    }

    .code-input {
      flex: 1;
    }

    .code-input input {
      text-align: center;
      font-size: 16px;
      letter-spacing: 2px;
      font-weight: 600;
      padding: 12px 14px !important;
    }

    .back-btn {
      background: #e5e7eb;
      color: var(--text);
      border: 0;
      padding: 10px 14px;
      border-radius: 8px;
      cursor: pointer;
      font-size: 14px;
      width: 100%;
      font-weight: 600;
      transition: background 0.2s;
      margin-top: 8px;
    }

    .back-btn:hover {
      background: #d1d5db;
    }

    .resend-code {
      font-size: 13px;
      text-align: center;
      color: var(--muted);
      margin-top: 12px;
    }

    .resend-code button {
      background: none;
      border: 0;
      color: var(--primary);
      cursor: pointer;
      text-decoration: underline;
      font-weight: 600;
    }

    .resend-code button:hover {
      color: #0c5aa0;
    }

    .timer {
      color: #dc2626;
      font-weight: 600;
    }

    /* Profile Page Styles */
    .profile-modal {
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.5);
      display: none;
      align-items: center;
      justify-content: center;
      z-index: 90;
    }

    .profile-modal.show {
      display: flex;
    }

    .profile-container {
      background: #fff;
      border-radius: 16px;
      box-shadow: 0 20px 60px rgba(15, 23, 42, 0.2);
      width: 95%;
      max-width: 500px;
      padding: 0;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      max-height: 90vh;
    }

    .profile-header {
      background: linear-gradient(135deg, #0369a1, #059669);
      color: #fff;
      padding: 32px 20px;
      text-align: center;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 12px;
    }

    .profile-avatar {
      width: 80px;
      height: 80px;
      border-radius: 50%;
      background: rgba(255, 255, 255, 0.3);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 36px;
      font-weight: 700;
      border: 3px solid #fff;
    }

    .profile-header h2 {
      margin: 0;
      font-size: 24px;
    }

    .profile-header p {
      margin: 0;
      font-size: 14px;
      opacity: 0.9;
    }

    .profile-body {
      flex: 1;
      overflow-y: auto;
      padding: 24px;
    }

    .profile-section {
      margin-bottom: 24px;
    }

    .profile-section h3 {
      margin: 0 0 12px 0;
      font-size: 14px;
      font-weight: 600;
      color: var(--text);
      text-transform: uppercase;
      letter-spacing: 0.5px;
    }

    .profile-field {
      display: flex;
      flex-direction: column;
      gap: 6px;
      margin-bottom: 12px;
    }

    .profile-field label {
      font-size: 12px;
      color: var(--muted);
      font-weight: 600;
    }

    .profile-field-value {
      font-size: 15px;
      color: var(--text);
      padding: 10px;
      background: #f8fafc;
      border-radius: 6px;
      border: 1px solid var(--border);
    }

    .profile-field input {
      font-size: 15px;
      padding: 10px;
      background: #fff;
      border-radius: 6px;
      border: 1px solid var(--border);
      font-family: inherit;
      transition: border-color 0.2s;
    }

    .profile-field input:focus {
      outline: 0;
      border-color: var(--primary);
      box-shadow: 0 0 0 3px rgba(3, 105, 161, 0.1);
    }

    .profile-stats {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
    }

    .stat-item {
      background: #f8fafc;
      padding: 12px;
      border-radius: 8px;
      text-align: center;
      border: 1px solid var(--border);
    }

    .stat-value {
      font-size: 20px;
      font-weight: 700;
      color: var(--primary);
    }

    .stat-label {
      font-size: 12px;
      color: var(--muted);
      margin-top: 4px;
    }

    .profile-footer {
      display: flex;
      gap: 8px;
      padding: 16px;
      border-top: 1px solid var(--border);
      background: #f8fafc;
    }

    .profile-btn {
      flex: 1;
      padding: 10px 16px;
      border: 0;
      border-radius: 8px;
      font-weight: 600;
      font-size: 14px;
      cursor: pointer;
      transition: all 0.2s;
    }

    .profile-btn-primary {
      background: var(--primary);
      color: #fff;
    }

    .profile-btn-primary:hover {
      background: #0c5aa0;
    }

    .profile-btn-secondary {
      background: #e5e7eb;
      color: var(--text);
    }

    .profile-btn-secondary:hover {
      background: #d1d5db;
    }

    .profile-edit-toggle {
      display: flex;
      gap: 6px;
      margin-bottom: 16px;
    }

    .profile-edit-toggle button {
      flex: 1;
      padding: 8px 12px;
      border: 1px solid var(--border);
      background: #fff;
      border-radius: 6px;
      cursor: pointer;
      font-size: 13px;
      font-weight: 600;
      transition: all 0.2s;
    }

    .profile-edit-toggle button.active {
      background: var(--primary);
      color: #fff;
      border-color: var(--primary);
    }

    .success-msg-profile {
      color: #059669;
      font-size: 13px;
      padding: 10px;
      background: #d1fae5;
      border-radius: 6px;
      display: none;
      margin-bottom: 12px;
    }

    .success-msg-profile.show {
      display: block;
    }

    .profile-image-upload {
      display: flex;
      flex-direction: column;
      gap: 12px;
      align-items: center;
      padding: 16px;
      border: 2px dashed var(--border);
      border-radius: 8px;
      background: #f8fafc;
      cursor: pointer;
      transition: all 0.2s;
    }

    .profile-image-upload:hover {
      border-color: var(--primary);
      background: #f0f9ff;
    }

    .profile-image-upload input[type="file"] {
      display: none;
    }

    .profile-image-preview {
      width: 100px;
      height: 100px;
      border-radius: 50%;
      object-fit: cover;
      border: 3px solid var(--primary);
      display: none;
    }

    .profile-image-preview.show {
      display: block;
    }

    .profile-image-upload-text {
      font-size: 13px;
      color: var(--muted);
      text-align: center;
    }

    .profile-image-upload-text strong {
      color: var(--primary);
    }

    .remove-image-btn {
      background: #fee2e2;
      color: #dc2626;
      border: 1px solid #fecaca;
      padding: 8px 12px;
      border-radius: 6px;
      font-size: 13px;
      cursor: pointer;
      transition: all 0.2s;
      display: none;
      width: 100%;
    }

    .remove-image-btn.show {
      display: block;
    }

    .remove-image-btn:hover {
      background: #fecaca;
    }

    /* Settings Page Styles */
    .settings-modal {
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.5);
      display: none;
      align-items: center;
      justify-content: center;
      z-index: 90;
    }

    .settings-modal.show {
      display: flex;
    }

    .settings-container {
      background: #fff;
      border-radius: 16px;
      box-shadow: 0 20px 60px rgba(15, 23, 42, 0.2);
      width: 95%;
      max-width: 600px;
      padding: 0;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      max-height: 90vh;
    }

    .settings-header {
      background: linear-gradient(135deg, #0369a1, #059669);
      color: #fff;
      padding: 24px 20px;
      text-align: center;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 8px;
    }

    .settings-header h2 {
      margin: 0;
      font-size: 24px;
    }

    .settings-header p {
      margin: 0;
      font-size: 14px;
      opacity: 0.9;
    }

    .settings-body {
      flex: 1;
      overflow-y: auto;
      padding: 24px;
    }

    .settings-section {
      margin-bottom: 28px;
      padding-bottom: 20px;
      border-bottom: 1px solid var(--border);
    }

    .settings-section:last-child {
      border-bottom: none;
      margin-bottom: 0;
    }

    .settings-section h3 {
      margin: 0 0 16px 0;
      font-size: 14px;
      font-weight: 600;
      color: var(--text);
      text-transform: uppercase;
      letter-spacing: 0.5px;
    }

    .settings-item {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      margin-bottom: 14px;
      padding: 12px;
      background: #f8fafc;
      border-radius: 8px;
      border: 1px solid var(--border);
    }

    .settings-item:last-child {
      margin-bottom: 0;
    }

    .settings-item-label {
      flex: 1;
      display: flex;
      flex-direction: column;
      gap: 4px;
    }

    .settings-item-label strong {
      font-size: 14px;
      color: var(--text);
    }

    .settings-item-label small {
      font-size: 12px;
      color: var(--muted);
    }

    .settings-item-control {
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .toggle-switch {
      position: relative;
      width: 48px;
      height: 24px;
      background: #ccc;
      border-radius: 12px;
      cursor: pointer;
      transition: background 0.3s;
    }

    .toggle-switch.active {
      background: var(--accent);
    }

    .toggle-switch::after {
      content: '';
      position: absolute;
      top: 2px;
      left: 2px;
      width: 20px;
      height: 20px;
      background: #fff;
      border-radius: 50%;
      transition: left 0.3s;
    }

    .toggle-switch.active::after {
      left: 26px;
    }

    .settings-select {
      padding: 8px 12px;
      border: 1px solid var(--border);
      border-radius: 6px;
      font-size: 14px;
      font-family: inherit;
      cursor: pointer;
      background: #fff;
    }

    .settings-footer {
      display: flex;
      gap: 8px;
      padding: 16px;
      border-top: 1px solid var(--border);
      background: #f8fafc;
    }

    .settings-btn {
      flex: 1;
      padding: 10px 16px;
      border: 0;
      border-radius: 8px;
      font-weight: 600;
      font-size: 14px;
      cursor: pointer;
      transition: all 0.2s;
    }

    .settings-btn-primary {
      background: var(--primary);
      color: #fff;
    }

    .settings-btn-primary:hover {
      background: #0c5aa0;
    }

    .settings-btn-secondary {
      background: #e5e7eb;
      color: var(--text);
    }

    .settings-btn-secondary:hover {
      background: #d1d5db;
    }

    .settings-btn-danger {
      background: #fee2e2;
      color: #dc2626;
    }

    .settings-btn-danger:hover {
      background: #fecaca;
    }

    .success-msg-settings {
      color: #059669;
      font-size: 13px;
      padding: 10px;
      background: #d1fae5;
      border-radius: 6px;
      display: none;
      margin-bottom: 16px;
    }

    .success-msg-settings.show {
      display: block;
    }

    /* Credential Confirmation Modal */
    .credential-modal {
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.5);
      display: none;
      align-items: center;
      justify-content: center;
      z-index: 95;
    }

    .credential-modal.show {
      display: flex;
    }

    .credential-container {
      background: #fff;
      border-radius: 16px;
      box-shadow: 0 20px 60px rgba(15, 23, 42, 0.2);
      width: 95%;
      max-width: 420px;
      padding: 40px;
      text-align: center;
      animation: slideUp 0.3s ease;
    }

    @keyframes slideUp {
      from {
        transform: translateY(20px);
        opacity: 0;
      }

      to {
        transform: translateY(0);
        opacity: 1;
      }
    }

    .credential-header {
      display: flex;
      align-items: center;
      justify-content: center;
      width: 60px;
      height: 60px;
      border-radius: 50%;
      background: #d1fae5;
      color: #059669;
      font-size: 28px;
      margin: 0 auto 16px;
    }

    .credential-container h2 {
      margin: 0 0 8px 0;
      font-size: 22px;
      color: var(--text);
    }

    .credential-container p {
      margin: 0 0 24px 0;
      color: var(--muted);
      font-size: 14px;
    }

    .credential-field {
      background: #f8fafc;
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 12px;
      margin-bottom: 12px;
      text-align: left;
    }

    .credential-field label {
      display: block;
      font-size: 12px;
      color: var(--muted);
      font-weight: 600;
      margin-bottom: 4px;
    }

    .credential-field-value {
      font-size: 15px;
      color: var(--text);
      word-break: break-all;
      font-weight: 500;
    }

    .credential-actions {
      display: flex;
      gap: 10px;
      margin-top: 24px;
    }

    .credential-btn {
      flex: 1;
      padding: 12px 16px;
      border: 0;
      border-radius: 8px;
      font-weight: 600;
      font-size: 14px;
      cursor: pointer;
      transition: all 0.2s;
    }

    .credential-btn-primary {
      background: var(--primary);
      color: #fff;
    }

    .credential-btn-primary:hover {
      background: #0c5aa0;
    }
  </style>
</head>

<body>
  <!-- Decorative SVG wave background -->
  <div style="position:fixed;top:0;left:0;width:100vw;height:180px;z-index:0;pointer-events:none;">
    <svg viewBox="0 0 1440 180" fill="none" xmlns="http://www.w3.org/2000/svg" style="width:100%;height:100%">
      <path d="M0,80 C360,180 1080,0 1440,100 L1440,0 L0,0 Z" fill="#bae6fd" />
    </svg>
  </div>

  <!-- Credential Confirmation Modal -->
  <div id="credentialModal" class="credential-modal">
    <div class="credential-container">
      <div class="credential-header">✓</div>
      <h2>Login Successful</h2>
      <p>Here are your credentials</p>
      <div class="credential-field">
        <label>Email / Username</label>
        <div class="credential-field-value" id="credentialEmail">demo@example.com</div>
      </div>
      <div class="credential-field">
        <label>Login Time</label>
        <div class="credential-field-value" id="credentialTime">Today, 10:30 AM</div>
      </div>
      <div class="credential-actions">
        <button type="button" class="credential-btn credential-btn-primary" id="closeCredentialBtn">Continue to
          Dashboard</button>
      </div>
    </div>
  </div>

  <!-- Login Page -->
  <div id="loginPage" class="login-page">
    <div class="login-container">
      <div class="login-header">
        <div class="login-logo">RR</div>
        <h2>RR SIMULATION</h2>
        <p>Interactive Learning Platform</p>
      </div>

      <div id="errorMsg" class="error-msg"></div>

      <!-- Login Form -->
      <form id="loginForm" class="login-form">
        <div class="form-group">
          <label for="loginEmail">Email or Username</label>
          <input id="loginEmail" type="text" placeholder="Enter your email or username" required />
        </div>
        <div class="form-group">
          <label for="loginPassword">Password</label>
          <input id="loginPassword" type="password" placeholder="Enter your password" required />
        </div>
        <div class="form-checkbox">
          <input id="rememberMe" type="checkbox" />
          <label for="rememberMe" style="margin:0;cursor:pointer;">Remember me</label>
        </div>
        <div class="forgot-password-link">
          <a id="forgotPasswordLink">Forgot password?</a>
        </div>
        <button type="submit" class="login-btn">Login</button>
        <div
          style="background:#ede9fe;border:1px solid #ddd6fe;border-radius:8px;padding:10px;margin-top:12px;font-size:12px;color:#6b21a8;">
          <strong>Demo Credentials:</strong><br />
          Email: demo@example.com<br />
          Password: password123<br />
          <br />
          <strong>Or try:</strong><br />
          Email: sarah@example.com<br />
          Password: password123
        </div>
      </form>

      <div class="login-divider">or</div>

      <!-- Signup Form (Hidden by default) -->
      <form id="signupForm" class="login-form" style="display:none;">
        <div class="form-group">
          <label for="signupName">Full Name</label>
          <input id="signupName" type="text" placeholder="Enter your full name" required />
        </div>
        <div class="form-group">
          <label for="signupEmail">Email</label>
          <input id="signupEmail" type="email" placeholder="Enter your email" required />
        </div>
        <div class="form-group">
          <label for="signupPassword">Password</label>
          <input id="signupPassword" type="password" placeholder="Create a password" required />
        </div>
        <div class="form-group">
          <label for="signupConfirm">Confirm Password</label>
          <input id="signupConfirm" type="password" placeholder="Confirm your password" required />
        </div>
        <button type="submit" class="login-btn">Sign Up</button>
      </form>

      <div class="toggle-form">
        <span id="toggleText">Don't have an account?</span>
        <button id="toggleFormBtn" type="button">Sign up</button>
      </div>
    </div>
  </div>

  <!-- Forgot Password Page -->
  <div id="forgotPasswordPage" class="login-page" style="display:none;">
    <div class="login-container">
      <div class="login-header">
        <div class="login-logo">RR</div>
        <h2>Reset Password</h2>
        <p>Enter your email to receive a reset code</p>
      </div>

      <div id="forgotErrorMsg" class="error-msg"></div>
      <div id="forgotSuccessMsg" class="success-msg"></div>

      <!-- Step 1: Email Entry -->
      <form id="forgotEmailForm" class="login-form" style="display:none;">
        <div class="info-text">We'll send you a verification code to reset your password.</div>
        <div class="form-group">
          <label for="forgotEmail">Email Address</label>
          <input id="forgotEmail" type="email" placeholder="Enter your registered email" required />
        </div>
        <button type="submit" class="login-btn">Send Reset Code</button>
        <button type="button" class="back-btn" id="backToLoginBtn1">Back to Login</button>
      </form>

      <!-- Step 2: Code Verification -->
      <form id="forgotCodeForm" class="login-form" style="display:none;">
        <div class="info-text">Enter the 6-digit code sent to your email.</div>
        <div class="form-group">
          <label for="resetCode">Verification Code</label>
          <div class="code-input-group">
            <input id="resetCode" type="text" placeholder="000000" maxlength="6" pattern="[0-9]" class="code-input"
              required />
          </div>
        </div>
        <button type="submit" class="login-btn">Verify Code</button>
        <div class="resend-code">
          Didn't receive code? <button type="button" id="resendCodeBtn">Resend</button>
          <span id="resendTimer"></span>
        </div>
        <button type="button" class="back-btn" id="backToLoginBtn2">Back to Login</button>
      </form>

      <!-- Step 3: New Password -->
      <form id="forgotPasswordForm" class="login-form" style="display:none;">
        <div class="info-text">Create a new password for your account.</div>
        <div class="form-group">
          <label for="newPassword">New Password</label>
          <input id="newPassword" type="password" placeholder="Create a new password" required />
        </div>
        <div class="form-group">
          <label for="confirmNewPassword">Confirm Password</label>
          <input id="confirmNewPassword" type="password" placeholder="Confirm your password" required />
        </div>
        <button type="submit" class="login-btn">Reset Password</button>
        <button type="button" class="back-btn" id="backToLoginBtn3">Back to Login</button>
      </form>
    </div>
  </div>

  <!-- Profile Modal -->
  <div id="profileModal" class="profile-modal">
    <div class="profile-container">
      <div class="profile-header">
        <div class="profile-avatar" id="profileAvatarLarge">JD</div>
        <h2 id="profileName">John Doe</h2>
        <p id="profileEmailHeader">john@example.com</p>
      </div>

      <div class="profile-body">
        <div class="success-msg-profile" id="profileSuccessMsg"></div>

        <div class="profile-edit-toggle">
          <button class="active" id="viewModeBtn">View Profile</button>
          <button id="editModeBtn">Edit Profile</button>
        </div>

        <!-- View Mode -->
        <div id="profileViewMode">
          <div class="profile-section">
            <h3>Personal Information</h3>
            <div class="profile-field">
              <label>Full Name</label>
              <div class="profile-field-value" id="viewName">John Doe</div>
            </div>
            <div class="profile-field">
              <label>Email Address</label>
              <div class="profile-field-value" id="viewEmail">john@example.com</div>
            </div>
            <div class="profile-field">
              <label>Member Since</label>
              <div class="profile-field-value" id="viewJoinDate">Today</div>
            </div>
          </div>

          <div class="profile-section">
            <h3>Activity</h3>
            <div class="profile-stats">
              <div class="stat-item">
                <div class="stat-value" id="viewSimsAccessed">0</div>
                <div class="stat-label">Simulations Accessed</div>
              </div>
              <div class="stat-item">
                <div class="stat-value" id="viewLoginCount">1</div>
                <div class="stat-label">Total Logins</div>
              </div>
            </div>
          </div>
        </div>

        <!-- Edit Mode -->
        <form id="profileEditMode" style="display:none;">
          <div class="profile-section">
            <h3>Profile Picture</h3>
            <div class="profile-image-upload" id="imageUploadArea">
              <input id="profileImageInput" type="file" accept="image/*" />
              <img id="profileImagePreview" class="profile-image-preview" alt="Profile preview" />
              <div class="profile-image-upload-text">
                <div>Click to upload or drag & drop</div>
                <div style="font-size:12px;margin-top:4px;">PNG, JPG up to 5MB</div>
              </div>
            </div>
            <button type="button" class="remove-image-btn" id="removeImageBtn">Remove Image</button>
          </div>

          <div class="profile-section">
            <h3>Edit Profile</h3>
            <div class="profile-field">
              <label for="editName">Full Name</label>
              <input id="editName" type="text" placeholder="Enter your full name" required />
            </div>
            <div class="profile-field">
              <label for="editEmail">Email Address</label>
              <input id="editEmail" type="email" placeholder="Enter your email" required />
            </div>
          </div>

          <div class="profile-section">
            <h3>Change Password</h3>
            <div class="profile-field">
              <label for="currentPassword">Current Password</label>
              <input id="currentPassword" type="password" placeholder="Enter current password" />
            </div>
            <div class="profile-field">
              <label for="newPasswordProfile">New Password</label>
              <input id="newPasswordProfile" type="password" placeholder="Enter new password" />
            </div>
            <div class="profile-field">
              <label for="confirmPasswordProfile">Confirm Password</label>
              <input id="confirmPasswordProfile" type="password" placeholder="Confirm new password" />
            </div>
          </div>
        </form>
      </div>

      <div class="profile-footer">
        <button class="profile-btn profile-btn-secondary" id="closeProfileBtn">Close</button>
        <button class="profile-btn profile-btn-primary" id="saveProfileBtn" style="display:none;">Save Changes</button>
      </div>
    </div>
  </div>

  <!-- Settings Modal -->
  <div id="settingsModal" class="settings-modal">
    <div class="settings-container">
      <div class="settings-header">
        <h2>⚙️ Settings</h2>
        <p>Manage your preferences and account settings</p>
      </div>

      <div class="settings-body">
        <div class="success-msg-settings" id="settingsSuccessMsg"></div>

        <!-- Display Settings -->
        <div class="settings-section">
          <h3>Display</h3>
          <div class="settings-item">
            <div class="settings-item-label">
              <strong>Dark Mode</strong>
              <small>Enable dark theme for better visibility at night</small>
            </div>
            <div class="settings-item-control">
              <div class="toggle-switch" id="darkModeToggle"></div>
            </div>
          </div>
          <div class="settings-item">
            <div class="settings-item-label">
              <strong>Font Size</strong>
              <small>Adjust text size for better readability</small>
            </div>
            <div class="settings-item-control">
              <select class="settings-select" id="fontSizeSelect">
                <option value="small">Small</option>
                <option value="medium" selected>Medium</option>
                <option value="large">Large</option>
              </select>
            </div>
          </div>
        </div>

        <!-- Notifications -->
        <div class="settings-section">
          <h3>Notifications</h3>
          <div class="settings-item">
            <div class="settings-item-label">
              <strong>Email Notifications</strong>
              <small>Receive updates and announcements via email</small>
            </div>
            <div class="settings-item-control">
              <div class="toggle-switch active" id="emailNotifToggle"></div>
            </div>
          </div>
          <div class="settings-item">
            <div class="settings-item-label">
              <strong>Browser Notifications</strong>
              <small>Get alerts when new simulations are available</small>
            </div>
            <div class="settings-item-control">
              <div class="toggle-switch" id="browserNotifToggle"></div>
            </div>
          </div>
          <div class="settings-item">
            <div class="settings-item-label">
              <strong>Progress Reminders</strong>
              <small>Remind me to continue incomplete simulations</small>
            </div>
            <div class="settings-item-control">
              <div class="toggle-switch active" id="reminderToggle"></div>
            </div>
          </div>
        </div>

        <!-- Privacy & Security -->
        <div class="settings-section">
          <h3>Privacy & Security</h3>
          <div class="settings-item">
            <div class="settings-item-label">
              <strong>Two-Factor Authentication</strong>
              <small>Add an extra layer of security to your account</small>
            </div>
            <div class="settings-item-control">
              <div class="toggle-switch" id="twoFactorToggle"></div>
            </div>
          </div>
          <div class="settings-item">
            <div class="settings-item-label">
              <strong>Data Usage</strong>
              <small>Allow collection of learning analytics</small>
            </div>
            <div class="settings-item-control">
              <div class="toggle-switch active" id="dataUsageToggle"></div>
            </div>
          </div>
          <div class="settings-item">
            <div class="settings-item-label">
              <strong>Language</strong>
              <small>Choose your preferred language</small>
            </div>
            <div class="settings-item-control">
              <select class="settings-select" id="languageSelect">
                <option value="en" selected>English</option>
                <option value="es">Español</option>
                <option value="fr">Français</option>
                <option value="de">Deutsch</option>
              </select>
            </div>
          </div>
        </div>

        <!-- Account -->
        <div class="settings-section">
          <h3>Account</h3>
          <div class="settings-item">
            <div class="settings-item-label">
              <strong>Login Activity</strong>
              <small>View your recent login locations and devices</small>
            </div>
            <div class="settings-item-control">
              <button
                style="padding:8px 12px;background:var(--primary);color:#fff;border:0;border-radius:6px;cursor:pointer;font-size:13px;">View</button>
            </div>
          </div>
          <div class="settings-item">
            <div class="settings-item-label">
              <strong>Session Timeout</strong>
              <small>Automatically log out after inactivity</small>
            </div>
            <div class="settings-item-control">
              <select class="settings-select" id="timeoutSelect">
                <option value="15">15 minutes</option>
                <option value="30" selected>30 minutes</option>
                <option value="60">1 hour</option>
                <option value="240">4 hours</option>
              </select>
            </div>
          </div>
        </div>

        <!-- Data & Privacy -->
        <div class="settings-section">
          <h3>Data & Privacy</h3>
          <div class="settings-item">
            <div class="settings-item-label">
              <strong>Download Your Data</strong>
              <small>Get a copy of your personal data in JSON format</small>
            </div>
            <div class="settings-item-control">
              <button id="downloadDataBtn"
                style="padding:8px 12px;background:var(--primary);color:#fff;border:0;border-radius:6px;cursor:pointer;font-size:13px;">Download</button>
            </div>
          </div>
          <div class="settings-item">
            <div class="settings-item-label">
              <strong>Clear Cache</strong>
              <small>Remove cached data to free up space</small>
            </div>
            <div class="settings-item-control">
              <button id="clearCacheBtn"
                style="padding:8px 12px;background:#fef3c7;color:#92400e;border:0;border-radius:6px;cursor:pointer;font-size:13px;">Clear</button>
            </div>
          </div>
          <div class="settings-item">
            <div class="settings-item-label">
              <strong>Delete Account</strong>
              <small>Permanently delete your account and all data</small>
            </div>
            <div class="settings-item-control">
              <button id="deleteAccountBtn"
                style="padding:8px 12px;background:#fee2e2;color:#dc2626;border:0;border-radius:6px;cursor:pointer;font-size:13px;">Delete</button>
            </div>
          </div>
        </div>

        <div class="settings-section">
          <h3>Support</h3>
          <div class="settings-item">
            <div class="settings-item-label">
              <strong>Help Line</strong>
              <small>Contact support instantly via email or phone</small>
            </div>
            <div class="settings-item-control">
              <button id="helplineBtn"
                style="padding:8px 12px;background:#10b981;color:#fff;border:0;border-radius:6px;cursor:pointer;font-size:13px;">Helpline</button>
            </div>
          </div>
        </div>
      </div>

      <div class="settings-footer">
        <button class="settings-btn settings-btn-secondary" id="closeSettingsBtn">Close</button>
        <button class="settings-btn settings-btn-primary" id="saveSettingsBtn">Save Settings</button>
      </div>
    </div>
  </div>

  <!-- Main Dashboard -->
  <div id="app" style="position:relative;z-index:1;display:none;" class="dashboard-content">
    <header>
      <div class="container">
        <div class="brand">
          <div class="logo">RR</div>
          <div>
            <h1>RR SIMULATION</h1>
            <p>Interactive simulations</p>
          </div>
        </div>
        <div class="search-wrap">
          <div class="search" role="search" aria-label="Search simulations">
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" aria-hidden="true">
              <path d="M21 21l-4.35-4.35" stroke="currentColor" stroke-width="2" stroke-linecap="round"
                stroke-linejoin="round" />
              <circle cx="11" cy="11" r="6" stroke="currentColor" stroke-width="2" stroke-linecap="round"
                stroke-linejoin="round" />
            </svg>
            <input id="searchInput" type="search" placeholder="Search simulations, topics, or levels..."
              aria-label="Search simulations" />
            <button id="searchBtn" class="search-btn" aria-label="Search">Search</button>
          </div>
        </div>
        <div class="actions">
          <button id="filterToggle" class="filter-btn" aria-pressed="true" aria-controls="categories">Filters</button>
          <div class="user-menu" style="position:relative;">
            <div class="user-avatar" id="userAvatarBtn">
              <span id="userInitials">U</span>
            </div>
            <div class="user-dropdown" id="userDropdown">
              <button id="profileBtn">Profile</button>
              <button id="settingsBtn">Settings</button>
              <button class="logout-btn" id="logoutBtn">Logout</button>
            </div>
          </div>
        </div>
      </div>
    </header>

    <main>
      <section class="container" style="flex-direction:column;align-items:stretch;">
        <div class="categories" id="categories"></div>
        <div
          style="display:flex;align-items:center;justify-content:space-between;margin-bottom:12px;gap:10px;flex-wrap:wrap;">
          <h2 id="resultsHeading" style="margin:0;font-size:17px">0 simulations</h2>
        </div>
        <div id="grid" class="grid" aria-live="polite"></div>
        <div id="emptyState" class="empty" style="display:none;margin-top:14px;">
          <h3 style="margin:0 0 6px 0">No results</h3>
          <p style="margin:0">Try a different search or category.</p>
        </div>
      </section>
    </main>

    <footer>
      <div>Made by — RR group of companies</div>
      <div style="color:inherit;font-size:16px">© 2025-2029, rohanaraina</div>
    </footer>
  </div>

  <div id="modalRoot" aria-hidden="true"></div>

  <script>
    // =============== Authentication Logic ===============
    const storedUsers = JSON.parse(localStorage.getItem('users')) || {};

    // Initialize with demo users if no users exist
    const demoUsers = {
      'user_demo1': { name: 'John Smith', email: 'demo@example.com', password: 'password123' },
      'user_demo2': { name: 'Sarah Johnson', email: 'sarah@example.com', password: 'password123' },
      'user_demo3': { name: 'Test User', email: 'test@example.com', password: 'test123' }
    };

    // Merge demo users with existing users
    const users = Object.keys(storedUsers).length === 0 ? demoUsers : storedUsers;
    localStorage.setItem('users', JSON.stringify(users));

    let currentUser = JSON.parse(localStorage.getItem('currentUser')) || null;

    const loginPage = document.getElementById('loginPage');
    const appDashboard = document.getElementById('app');
    const loginForm = document.getElementById('loginForm');
    const signupForm = document.getElementById('signupForm');
    const toggleFormBtn = document.getElementById('toggleFormBtn');
    const toggleText = document.getElementById('toggleText');
    const errorMsg = document.getElementById('errorMsg');

    let isLoginMode = true;

    // =============== Forgot Password Logic ===============
    const forgotPasswordPage = document.getElementById('forgotPasswordPage');
    const forgotEmailForm = document.getElementById('forgotEmailForm');
    const forgotCodeForm = document.getElementById('forgotCodeForm');
    const forgotPasswordForm = document.getElementById('forgotPasswordForm');
    const forgotErrorMsg = document.getElementById('forgotErrorMsg');
    const forgotSuccessMsg = document.getElementById('forgotSuccessMsg');

    let passwordResetState = {
      email: null,
      resetCode: null,
      generatedCode: null,
      codeExpiry: null,
      resendCount: 0
    };

    let resendTimer = null;

    function showError(message, isForgot = false) {
      const msgEl = isForgot ? forgotErrorMsg : errorMsg;
      msgEl.textContent = message;
      msgEl.classList.add('show');
      setTimeout(() => {
        msgEl.classList.remove('show');
      }, 4000);
    }

    function showSuccess(message, isForgot = false) {
      const msgEl = isForgot ? forgotSuccessMsg : null;
      if (msgEl) {
        msgEl.textContent = message;
        msgEl.classList.add('show');
        setTimeout(() => {
          msgEl.classList.remove('show');
        }, 4000);
      }
    }

    function clearError(isForgot = false) {
      const msgEl = isForgot ? forgotErrorMsg : errorMsg;
      msgEl.classList.remove('show');
      msgEl.textContent = '';
    }

    function generateResetCode() {
      return Math.floor(100000 + Math.random() * 900000).toString();
    }

    function showForgotPasswordPage() {
      loginPage.style.display = 'none';
      appDashboard.style.display = 'none';
      forgotPasswordPage.style.display = 'flex';
      passwordResetState = { email: null, resetCode: null, generatedCode: null, codeExpiry: null, resendCount: 0 };
      clearError(true);
      document.getElementById('forgotEmail').value = '';
      document.getElementById('resetCode').value = '';
      document.getElementById('newPassword').value = '';
      document.getElementById('confirmNewPassword').value = '';
      forgotEmailForm.style.display = 'flex';
      forgotCodeForm.style.display = 'none';
      forgotPasswordForm.style.display = 'none';
    }

    function showLoginPage() {
      loginPage.style.display = 'flex';
      appDashboard.style.display = 'none';
      forgotPasswordPage.style.display = 'none';
    }

    // Forgot Password - Email Form
    document.getElementById('forgotPasswordLink').addEventListener('click', (e) => {
      e.preventDefault();
      showForgotPasswordPage();
    });

    forgotEmailForm.addEventListener('submit', (e) => {
      e.preventDefault();
      clearError(true);

      const email = document.getElementById('forgotEmail').value.trim();

      if (!email) {
        showError('Please enter your email', true);
        return;
      }

      // Check if email exists
      const user = Object.values(users).find(u => u.email === email);
      if (!user) {
        showError('Email not found in our system', true);
        return;
      }

      // Generate reset code
      const code = generateResetCode();
      passwordResetState.email = email;
      passwordResetState.generatedCode = code;
      passwordResetState.codeExpiry = Date.now() + 600000; // 10 minutes
      passwordResetState.resendCount = 0;

      console.log('Reset Code for demo:', code); // For testing
      showSuccess(`Reset code sent! (Demo code: ${code})`, true);

      // Move to code verification step
      setTimeout(() => {
        forgotEmailForm.style.display = 'none';
        forgotCodeForm.style.display = 'flex';
        document.getElementById('resetCode').focus();
        startResendTimer();
      }, 1500);
    });

    // Forgot Password - Code Verification
    forgotCodeForm.addEventListener('submit', (e) => {
      e.preventDefault();
      clearError(true);

      const enteredCode = document.getElementById('resetCode').value.trim();

      if (!enteredCode) {
        showError('Please enter the verification code', true);
        return;
      }

      if (enteredCode.length !== 6) {
        showError('Code must be 6 digits', true);
        return;
      }

      // Check if code is expired
      if (Date.now() > passwordResetState.codeExpiry) {
        showError('Reset code has expired. Please request a new one', true);
        forgotCodeForm.style.display = 'none';
        forgotEmailForm.style.display = 'flex';
        return;
      }

      // Verify code
      if (enteredCode !== passwordResetState.generatedCode) {
        showError('Invalid verification code', true);
        return;
      }

      showSuccess('Code verified!', true);

      // Move to password reset step
      setTimeout(() => {
        forgotCodeForm.style.display = 'none';
        forgotPasswordForm.style.display = 'flex';
        document.getElementById('newPassword').focus();
        clearInterval(resendTimer);
      }, 1500);
    });

    // Forgot Password - Password Reset
    forgotPasswordForm.addEventListener('submit', (e) => {
      e.preventDefault();
      clearError(true);

      const newPassword = document.getElementById('newPassword').value;
      const confirmPassword = document.getElementById('confirmNewPassword').value;

      if (!newPassword || !confirmPassword) {
        showError('Please fill in all fields', true);
        return;
      }

      if (newPassword.length < 6) {
        showError('Password must be at least 6 characters', true);
        return;
      }

      if (newPassword !== confirmPassword) {
        showError('Passwords do not match', true);
        return;
      }

      // Update user password
      const user = Object.values(users).find(u => u.email === passwordResetState.email);
      if (user) {
        user.password = newPassword;
        localStorage.setItem('users', JSON.stringify(users));
        showSuccess('Password reset successfully! Redirecting to login...', true);

        setTimeout(() => {
          showLoginPage();
          loginForm.reset();
          isLoginMode = true;
          loginForm.style.display = 'flex';
          signupForm.style.display = 'none';
          toggleText.textContent = "Don't have an account?";
          toggleFormBtn.textContent = 'Sign up';
        }, 2000);
      }
    });

    // Resend Code Timer
    function startResendTimer() {
      const timerEl = document.getElementById('resendTimer');
      const resendBtn = document.getElementById('resendCodeBtn');
      let timeLeft = 60;

      resendBtn.disabled = true;
      timerEl.innerHTML = ` <span class="timer">(${timeLeft}s)</span>`;

      resendTimer = setInterval(() => {
        timeLeft--;
        timerEl.innerHTML = ` <span class="timer">(${timeLeft}s)</span>`;

        if (timeLeft <= 0) {
          clearInterval(resendTimer);
          resendBtn.disabled = false;
          timerEl.innerHTML = '';
        }
      }, 1000);
    }

    // Resend Code
    document.getElementById('resendCodeBtn').addEventListener('click', (e) => {
      e.preventDefault();
      clearError(true);

      if (passwordResetState.resendCount >= 3) {
        showError('Maximum resend attempts reached. Please try again later', true);
        return;
      }

      const code = generateResetCode();
      passwordResetState.generatedCode = code;
      passwordResetState.codeExpiry = Date.now() + 600000;
      passwordResetState.resendCount++;

      console.log('New Reset Code:', code);
      showSuccess(`New code sent! (Demo code: ${code})`, true);
      document.getElementById('resetCode').value = '';

      const resendBtn = document.getElementById('resendCodeBtn');
      resendBtn.disabled = true;
      startResendTimer();
    });

    // Back buttons
    document.getElementById('backToLoginBtn1').addEventListener('click', () => {
      clearInterval(resendTimer);
      showLoginPage();
    });

    document.getElementById('backToLoginBtn2').addEventListener('click', () => {
      clearInterval(resendTimer);
      showLoginPage();
    });

    document.getElementById('backToLoginBtn3').addEventListener('click', () => {
      clearInterval(resendTimer);
      showLoginPage();
    });

    // Check if user is already logged in
    function checkAuth() {
      if (currentUser) {
        showDashboard();
      } else {
        showLoginPage();
      }
    }

    function showDashboard() {
      loginPage.style.display = 'none';
      appDashboard.style.display = 'block';
      appDashboard.classList.add('visible');
      forgotPasswordPage.style.display = 'none';
      updateUserDisplay();
      renderCategories();
      renderGrid();
      // Apply saved dark mode setting
      loadSettings();
      updateSettingsUI();
    }

    function updateUserDisplay() {
      if (currentUser) {
        const initials = currentUser.name.split(' ').map(n => n[0]).join('').toUpperCase().slice(0, 2);
        document.getElementById('userInitials').textContent = initials;
        document.getElementById('userAvatarBtn').title = currentUser.name;
      }
    }

    // Toggle between login and signup forms
    toggleFormBtn.addEventListener('click', (e) => {
      e.preventDefault();
      isLoginMode = !isLoginMode;

      if (isLoginMode) {
        loginForm.style.display = 'flex';
        signupForm.style.display = 'none';
        toggleText.textContent = "Don't have an account?";
        toggleFormBtn.textContent = 'Sign up';
      } else {
        loginForm.style.display = 'none';
        signupForm.style.display = 'flex';
        toggleText.textContent = 'Already have an account?';
        toggleFormBtn.textContent = 'Login';
      }
      clearError();
    });

    function clearError() {
      errorMsg.classList.remove('show');
      errorMsg.textContent = '';
    }

    // Login Form Handler
    loginForm.addEventListener('submit', (e) => {
      e.preventDefault();
      clearError();

      const email = document.getElementById('loginEmail').value.trim();
      const password = document.getElementById('loginPassword').value;
      const rememberMe = document.getElementById('rememberMe').checked;

      // Validate email/username
      if (!email || !password) {
        showError('Please fill in all fields');
        return;
      }

      // Check if user exists
      const user = Object.values(users).find(u =>
        u.email === email || u.name.toLowerCase() === email.toLowerCase()
      );

      if (!user) {
        showError('Invalid email/username or password');
        return;
      }

      // Validate password
      if (user.password !== password) {
        showError('Invalid email/username or password');
        return;
      }

      // Login successful
      currentUser = { name: user.name, email: user.email };
      localStorage.setItem('currentUser', JSON.stringify(currentUser));

      // Track login
      const allProfileData = JSON.parse(localStorage.getItem('allProfileData')) || {};
      if (!allProfileData[email]) {
        allProfileData[email] = {
          loginCount: 1,
          simsAccessed: 0,
          joinDate: new Date().toLocaleDateString()
        };
      } else {
        allProfileData[email].loginCount++;
      }
      localStorage.setItem('allProfileData', JSON.stringify(allProfileData));

      if (rememberMe) {
        localStorage.setItem('rememberMe', 'true');
      }

      // Show credential confirmation modal
      showCredentialModal(email);
      loginForm.reset();
    });

    // Signup Form Handler
    signupForm.addEventListener('submit', (e) => {
      e.preventDefault();
      clearError();

      const name = document.getElementById('signupName').value.trim();
      const email = document.getElementById('signupEmail').value.trim();
      const password = document.getElementById('signupPassword').value;
      const confirmPassword = document.getElementById('signupConfirm').value;

      // Validation
      if (!name || !email || !password || !confirmPassword) {
        showError('Please fill in all fields');
        return;
      }

      if (password.length < 6) {
        showError('Password must be at least 6 characters');
        return;
      }

      if (password !== confirmPassword) {
        showError('Passwords do not match');
        return;
      }

      if (!email.includes('@')) {
        showError('Please enter a valid email');
        return;
      }

      // Check if email already exists
      if (Object.values(users).some(u => u.email === email)) {
        showError('Email already registered');
        return;
      }

      // Create new user
      const userId = 'user_' + Date.now();
      users[userId] = { name, email, password };
      localStorage.setItem('users', JSON.stringify(users));

      // Auto-login
      currentUser = { name, email };
      localStorage.setItem('currentUser', JSON.stringify(currentUser));

      showDashboard();
      signupForm.reset();
    });

    // Logout Handler
    document.getElementById('logoutBtn').addEventListener('click', () => {
      currentUser = null;
      localStorage.removeItem('currentUser');
      document.getElementById('userDropdown').classList.remove('show');
      showLoginPage();
      loginForm.reset();
      isLoginMode = true;
      loginForm.style.display = 'flex';
      signupForm.style.display = 'none';
      toggleText.textContent = "Don't have an account?";
      toggleFormBtn.textContent = 'Sign up';
    });

    // User avatar dropdown toggle
    document.getElementById('userAvatarBtn').addEventListener('click', () => {
      document.getElementById('userDropdown').classList.toggle('show');
    });

    // Close dropdown when clicking outside
    document.addEventListener('click', (e) => {
      const dropdown = document.getElementById('userDropdown');
      const avatar = document.getElementById('userAvatarBtn');
      if (!avatar.contains(e.target) && !dropdown.contains(e.target)) {
        dropdown.classList.remove('show');
      }
    });

    // Profile and Settings (placeholder handlers)
    document.getElementById('profileBtn').addEventListener('click', () => {
      showProfileModal();
      document.getElementById('userDropdown').classList.remove('show');
    });

    document.getElementById('settingsBtn').addEventListener('click', () => {
      showSettingsModal();
      document.getElementById('userDropdown').classList.remove('show');
    });

    // =============== Profile Modal Logic ===============
    const profileModal = document.getElementById('profileModal');
    const viewModeBtn = document.getElementById('viewModeBtn');
    const editModeBtn = document.getElementById('editModeBtn');
    const profileViewMode = document.getElementById('profileViewMode');
    const profileEditMode = document.getElementById('profileEditMode');
    const saveProfileBtn = document.getElementById('saveProfileBtn');
    const closeProfileBtn = document.getElementById('closeProfileBtn');
    const profileSuccessMsg = document.getElementById('profileSuccessMsg');

    let profileData = {
      loginCount: 1,
      simsAccessed: 0,
      joinDate: new Date().toLocaleDateString(),
      profileImage: null
    };

    function loadProfileData() {
      const allProfileData = JSON.parse(localStorage.getItem('allProfileData')) || {};
      const userEmail = currentUser?.email;
      if (userEmail && allProfileData[userEmail]) {
        profileData = allProfileData[userEmail];
      }
    }

    function saveProfileData() {
      const allProfileData = JSON.parse(localStorage.getItem('allProfileData')) || {};
      const userEmail = currentUser?.email;
      if (userEmail) {
        allProfileData[userEmail] = profileData;
        localStorage.setItem('allProfileData', JSON.stringify(allProfileData));
      }
    }

    function showProfileModal() {
      loadProfileData();
      const user = currentUser;
      if (!user) return;

      // Update header with image if available
      const avatarEl = document.getElementById('profileAvatarLarge');
      if (profileData.profileImage) {
        avatarEl.style.background = 'none';
        avatarEl.innerHTML = `<img src="${profileData.profileImage}" alt="${user.name}" style="width:100%;height:100%;border-radius:50%;object-fit:cover;" />`;
      } else {
        const initials = user.name.split(' ').map(n => n[0]).join('').toUpperCase().slice(0, 2);
        avatarEl.style.background = 'linear-gradient(135deg, #0369a1, #059669)';
        avatarEl.textContent = initials;
      }
      document.getElementById('profileName').textContent = user.name;
      document.getElementById('profileEmailHeader').textContent = user.email;

      // Update view mode
      document.getElementById('viewName').textContent = user.name;
      document.getElementById('viewEmail').textContent = user.email;
      document.getElementById('viewJoinDate').textContent = profileData.joinDate;
      document.getElementById('viewSimsAccessed').textContent = profileData.simsAccessed;
      document.getElementById('viewLoginCount').textContent = profileData.loginCount;

      // Update edit mode
      document.getElementById('editName').value = user.name;
      document.getElementById('editEmail').value = user.email;
      document.getElementById('currentPassword').value = '';
      document.getElementById('newPasswordProfile').value = '';
      document.getElementById('confirmPasswordProfile').value = '';

      // Update image preview in edit mode
      const imgPreview = document.getElementById('profileImagePreview');
      const removeBtn = document.getElementById('removeImageBtn');
      if (profileData.profileImage) {
        imgPreview.src = profileData.profileImage;
        imgPreview.classList.add('show');
        removeBtn.classList.add('show');
      } else {
        imgPreview.classList.remove('show');
        removeBtn.classList.remove('show');
      }

      // Show view mode
      profileViewMode.style.display = 'block';
      profileEditMode.style.display = 'none';
      viewModeBtn.classList.add('active');
      editModeBtn.classList.remove('active');
      saveProfileBtn.style.display = 'none';
      profileSuccessMsg.classList.remove('show');

      profileModal.classList.add('show');
    }

    function closeProfileModal() {
      profileModal.classList.remove('show');
    }

    viewModeBtn.addEventListener('click', () => {
      profileViewMode.style.display = 'block';
      profileEditMode.style.display = 'none';
      viewModeBtn.classList.add('active');
      editModeBtn.classList.remove('active');
      saveProfileBtn.style.display = 'none';
    });

    editModeBtn.addEventListener('click', () => {
      profileViewMode.style.display = 'none';
      profileEditMode.style.display = 'block';
      viewModeBtn.classList.remove('active');
      editModeBtn.classList.add('active');
      saveProfileBtn.style.display = 'block';
    });

    closeProfileBtn.addEventListener('click', closeProfileModal);

    // Close modal when clicking outside
    profileModal.addEventListener('click', (e) => {
      if (e.target === profileModal) {
        closeProfileModal();
      }
    });

    // Save Profile Changes
    saveProfileBtn.addEventListener('click', (e) => {
      e.preventDefault();
      profileSuccessMsg.classList.remove('show');

      const newName = document.getElementById('editName').value.trim();
      const newEmail = document.getElementById('editEmail').value.trim();
      const currentPass = document.getElementById('currentPassword').value;
      const newPass = document.getElementById('newPasswordProfile').value;
      const confirmPass = document.getElementById('confirmPasswordProfile').value;

      // Validation
      if (!newName || !newEmail) {
        alert('Please fill in all required fields');
        return;
      }

      if (!newEmail.includes('@')) {
        alert('Please enter a valid email');
        return;
      }

      // Update name and email
      const userEntry = Object.values(users).find(u => u.email === currentUser.email);
      if (userEntry) {
        userEntry.name = newName;
        userEntry.email = newEmail;
        currentUser.name = newName;
        currentUser.email = newEmail;
        localStorage.setItem('currentUser', JSON.stringify(currentUser));
        localStorage.setItem('users', JSON.stringify(users));

        // Handle password change if provided
        if (newPass || confirmPass) {
          if (!currentPass) {
            alert('Please enter your current password to change it');
            return;
          }

          if (userEntry.password !== currentPass) {
            alert('Current password is incorrect');
            return;
          }

          if (newPass.length < 6) {
            alert('New password must be at least 6 characters');
            return;
          }

          if (newPass !== confirmPass) {
            alert('New passwords do not match');
            return;
          }

          userEntry.password = newPass;
          localStorage.setItem('users', JSON.stringify(users));
        }

        // Show success message
        profileSuccessMsg.textContent = 'Profile updated successfully!';
        profileSuccessMsg.classList.add('show');

        // Update user avatar in header
        const userAvatar = document.getElementById('userAvatarBtn');
        if (profileData.profileImage) {
          userAvatar.style.background = 'none';
          userAvatar.style.overflow = 'hidden';
          userAvatar.innerHTML = `<img src="${profileData.profileImage}" alt="${newName}" style="width:100%;height:100%;border-radius:50%;object-fit:cover;" />`;
        } else {
          const initials = newName.split(' ').map(n => n[0]).join('').toUpperCase().slice(0, 2);
          userAvatar.style.background = 'linear-gradient(135deg, #0369a1, #059669)';
          userAvatar.innerHTML = `<span id="userInitials">${initials}</span>`;
        }

        // Update display
        updateUserDisplay();
        setTimeout(() => {
          showProfileModal();
        }, 1500);
      }
    });

    profileEditMode.addEventListener('submit', (e) => {
      e.preventDefault();
      saveProfileBtn.click();
    });

    // Profile Image Upload Handlers
    const imageUploadArea = document.getElementById('imageUploadArea');
    const profileImageInput = document.getElementById('profileImageInput');
    const removeImageBtn = document.getElementById('removeImageBtn');

    imageUploadArea.addEventListener('click', () => {
      profileImageInput.click();
    });

    // Drag and drop
    imageUploadArea.addEventListener('dragover', (e) => {
      e.preventDefault();
      imageUploadArea.style.borderColor = 'var(--primary)';
      imageUploadArea.style.background = '#f0f9ff';
    });

    imageUploadArea.addEventListener('dragleave', () => {
      imageUploadArea.style.borderColor = 'var(--border)';
      imageUploadArea.style.background = '#f8fafc';
    });

    imageUploadArea.addEventListener('drop', (e) => {
      e.preventDefault();
      imageUploadArea.style.borderColor = 'var(--border)';
      imageUploadArea.style.background = '#f8fafc';

      const files = e.dataTransfer.files;
      if (files.length > 0) {
        handleImageUpload(files[0]);
      }
    });

    profileImageInput.addEventListener('change', (e) => {
      if (e.target.files.length > 0) {
        handleImageUpload(e.target.files[0]);
      }
    });

    removeImageBtn.addEventListener('click', (e) => {
      e.preventDefault();
      profileData.profileImage = null;
      saveProfileData();
      profileImageInput.value = '';
      document.getElementById('profileImagePreview').classList.remove('show');
      removeImageBtn.classList.remove('show');
    });

    function handleImageUpload(file) {
      // Validate file type
      if (!file.type.startsWith('image/')) {
        alert('Please upload an image file');
        return;
      }

      // Validate file size (5MB)
      if (file.size > 5 * 1024 * 1024) {
        alert('Image size must be less than 5MB');
        return;
      }

      const reader = new FileReader();
      reader.onload = (e) => {
        const imageData = e.target.result;
        profileData.profileImage = imageData;
        saveProfileData();

        // Update preview
        const imgPreview = document.getElementById('profileImagePreview');
        imgPreview.src = imageData;
        imgPreview.classList.add('show');
        removeImageBtn.classList.add('show');
      };
      reader.readAsDataURL(file);
    }

    // =============== Settings Modal Logic ===============
    const settingsModal = document.getElementById('settingsModal');
    const closeSettingsBtn = document.getElementById('closeSettingsBtn');
    const saveSettingsBtn = document.getElementById('saveSettingsBtn');
    const settingsSuccessMsg = document.getElementById('settingsSuccessMsg');

    // Toggle switches
    const darkModeToggle = document.getElementById('darkModeToggle');
    const emailNotifToggle = document.getElementById('emailNotifToggle');
    const browserNotifToggle = document.getElementById('browserNotifToggle');
    const reminderToggle = document.getElementById('reminderToggle');
    const twoFactorToggle = document.getElementById('twoFactorToggle');
    const dataUsageToggle = document.getElementById('dataUsageToggle');

    // Selects
    const fontSizeSelect = document.getElementById('fontSizeSelect');
    const languageSelect = document.getElementById('languageSelect');
    const timeoutSelect = document.getElementById('timeoutSelect');

    // Data
    let userSettings = {
      darkMode: false,
      emailNotifications: true,
      browserNotifications: false,
      progressReminders: true,
      twoFactorAuth: false,
      dataUsage: true,
      fontSize: 'medium',
      language: 'en',
      sessionTimeout: '30'
    };

    function loadSettings() {
      const allSettings = JSON.parse(localStorage.getItem('allUserSettings')) || {};
      const userEmail = currentUser?.email;
      if (userEmail && allSettings[userEmail]) {
        userSettings = { ...userSettings, ...allSettings[userEmail] };
      }
    }

    function saveSettings() {
      const allSettings = JSON.parse(localStorage.getItem('allUserSettings')) || {};
      const userEmail = currentUser?.email;
      if (userEmail) {
        allSettings[userEmail] = userSettings;
        localStorage.setItem('allUserSettings', JSON.stringify(allSettings));
      }
    }

    function updateSettingsUI() {
      // Update toggles
      darkModeToggle.classList.toggle('active', userSettings.darkMode);
      emailNotifToggle.classList.toggle('active', userSettings.emailNotifications);
      browserNotifToggle.classList.toggle('active', userSettings.browserNotifications);
      reminderToggle.classList.toggle('active', userSettings.progressReminders);
      twoFactorToggle.classList.toggle('active', userSettings.twoFactorAuth);
      dataUsageToggle.classList.toggle('active', userSettings.dataUsage);

      // Update selects
      fontSizeSelect.value = userSettings.fontSize;
      languageSelect.value = userSettings.language;
      timeoutSelect.value = userSettings.sessionTimeout;

      // Apply dark mode
      if (userSettings.darkMode) {
        document.body.classList.add('dark-mode');
      } else {
        document.body.classList.remove('dark-mode');
      }

      // Apply font size
      document.documentElement.style.fontSize = userSettings.fontSize === 'small' ? '13px' : userSettings.fontSize === 'large' ? '17px' : '15px';
    }

    function showSettingsModal() {
      loadSettings();
      updateSettingsUI();
      settingsSuccessMsg.classList.remove('show');
      settingsModal.classList.add('show');
    }

    function closeSettingsModal() {
      settingsModal.classList.remove('show');
    }

    // Toggle switch event listeners
    const toggles = [
      { element: darkModeToggle, key: 'darkMode' },
      { element: emailNotifToggle, key: 'emailNotifications' },
      { element: browserNotifToggle, key: 'browserNotifications' },
      { element: reminderToggle, key: 'progressReminders' },
      { element: twoFactorToggle, key: 'twoFactorAuth' },
      { element: dataUsageToggle, key: 'dataUsage' }
    ];

    toggles.forEach(toggle => {
      toggle.element.addEventListener('click', () => {
        userSettings[toggle.key] = !userSettings[toggle.key];
        toggle.element.classList.toggle('active');
        // Apply changes immediately for dark mode
        if (toggle.key === 'darkMode') {
          updateSettingsUI();
        }
      });
    });

    // Select event listeners
    fontSizeSelect.addEventListener('change', (e) => {
      userSettings.fontSize = e.target.value;
    });

    languageSelect.addEventListener('change', (e) => {
      userSettings.language = e.target.value;
    });

    timeoutSelect.addEventListener('change', (e) => {
      userSettings.sessionTimeout = e.target.value;
    });

    // Save settings button
    saveSettingsBtn.addEventListener('click', () => {
      saveSettings();
      updateSettingsUI();
      settingsSuccessMsg.textContent = 'Settings saved successfully!';
      settingsSuccessMsg.classList.add('show');
      setTimeout(() => {
        settingsSuccessMsg.classList.remove('show');
      }, 3000);
    });

    // Close button
    closeSettingsBtn.addEventListener('click', closeSettingsModal);

    // Close modal when clicking outside
    settingsModal.addEventListener('click', (e) => {
      if (e.target === settingsModal) {
        closeSettingsModal();
      }
    });

    // Data export button
    document.getElementById('downloadDataBtn').addEventListener('click', () => {
      const userData = {
        profile: currentUser,
        profileData: profileData,
        settings: userSettings,
        exportDate: new Date().toISOString()
      };

      const dataStr = JSON.stringify(userData, null, 2);
      const dataBlob = new Blob([dataStr], { type: 'application/json' });
      const url = URL.createObjectURL(dataBlob);
      const link = document.createElement('a');
      link.href = url;
      link.download = `rr-simulation-data-${new Date().getTime()}.json`;
      link.click();
      URL.revokeObjectURL(url);
    });

    ;

    // Helpline button
    document.getElementById('helplineBtn').addEventListener('click', () => {
      const supportPhone = 7006461525
      const supportEmail = 'support@rr-simulation.com';
      const mailLink = `mailto:${supportEmail}?subject=RR%20Simulation%20Help%20Request`;

      const opened = window.open(mailLink, '_blank');
      if (!opened) {
        alert(`Contact support at ${supportEmail} or ${supportPhone}`);
      }

      settingsSuccessMsg.textContent = 'Helpline support opened. Check your email client or use the phone number.';
      settingsSuccessMsg.classList.add('show');
      setTimeout(() => {
        settingsSuccessMsg.classList.remove('show');
      }, 4000);
    });

    // Delete account button
    document.getElementById('deleteAccountBtn').addEventListener('click', () => {
      if (confirm('Are you absolutely sure? This will permanently delete your account and all associated data. This action cannot be undone.')) {
        if (confirm('Type "DELETE" in your mind to confirm permanent account deletion.')) {
          // Remove user from users object
          const userToDelete = Object.keys(users).find(key => users[key].email === currentUser.email);
          if (userToDelete) {
            delete users[userToDelete];
            localStorage.setItem('users', JSON.stringify(users));
          }

          // Remove user data
          const allProfileData = JSON.parse(localStorage.getItem('allProfileData')) || {};
          delete allProfileData[currentUser.email];
          localStorage.setItem('allProfileData', JSON.stringify(allProfileData));

          // Remove user settings
          const allSettings = JSON.parse(localStorage.getItem('allUserSettings')) || {};
          delete allSettings[currentUser.email];
          localStorage.setItem('allUserSettings', JSON.stringify(allSettings));

          // Logout
          currentUser = null;
          localStorage.removeItem('currentUser');
          closeSettingsModal();
          showLoginPage();
          alert('Your account has been permanently deleted.');
        }
      }
    });

    // =============== Credential Modal Logic ===============
    const credentialModal = document.getElementById('credentialModal');
    const closeCredentialBtn = document.getElementById('closeCredentialBtn');

    function showCredentialModal(email) {
      const now = new Date();
      const timeString = now.toLocaleString('en-US', {
        weekday: 'short',
        month: 'short',
        day: 'numeric',
        hour: '2-digit',
        minute: '2-digit',
        hour12: true
      });

      document.getElementById('credentialEmail').textContent = email;
      document.getElementById('credentialTime').textContent = timeString;
      credentialModal.classList.add('show');
    }

    function closeCredentialModalAndShowDashboard() {
      credentialModal.classList.remove('show');
      showDashboard();
    }

    closeCredentialBtn.addEventListener('click', closeCredentialModalAndShowDashboard);

    // Close credential modal when clicking outside
    credentialModal.addEventListener('click', (e) => {
      if (e.target === credentialModal) {
        closeCredentialModalAndShowDashboard();
      }
    });

    // =============== Dashboard Logic ===============

    const categories = ["All", "Physics", "Chemistry", "Mechanics", "Math", "Graphic", "Bee"];

    const simsData = [
      { id: "s1", title: "Projectile Motion", authors: "rohan", level: "Undergraduate", category: "Physics", thumbnail: "images/test.jpg", url: "https://phet.colorado.edu/sims/html/projectile-motion/latest/projectile-motion_all.html" },
      { id: "s2", title: "Molecules and Light", authors: "rohan", level: "Undergraduate", category: "Chemistry", thumbnail: "images/test1.png", url: "https://phet.colorado.edu/sims/html/molecules-and-light/latest/molecules-and-light_all.html" },
      { id: "s3", title: "Energy Skate Park", authors: "rohan", level: "Undergraduate", category: "Physics", thumbnail: "https://placehold.co/800x450/fef3c7/b45309?text=Energy+Skate+Park", url: "https://phet.colorado.edu/sims/html/energy-skate-park/latest/energy-skate-park_en.html" },
      { id: "s4", title: "Graphing Lines", authors: "rohan", level: "Undergraduate", category: "Math", thumbnail: "https://placehold.co/800x450/ede9fe/6d28d9?text=Graphing+Lines", url: "https://phet.colorado.edu/sims/html/graphing-lines/latest/graphing-lines_en.html" },
      { id: "s5", title: "Climate Change", authors: "rohan", level: "Undergraduate", category: "Graphic", thumbnail: "https://placehold.co/800x450/fee2e2/dc2626?text=Climate+Change", url: "https://phet.colorado.edu/sims/html/climate-change/latest/climate-change_en.html" }
    ];

    const categoriesEl = document.getElementById('categories');
    const gridEl = document.getElementById('grid');
    const searchInput = document.getElementById('searchInput');
    const resultsHeading = document.getElementById('resultsHeading');
    const emptyState = document.getElementById('emptyState');
    const modalRoot = document.getElementById('modalRoot');
    const searchBtn = document.getElementById('searchBtn');
    const filterToggleBtn = document.getElementById('filterToggle');

    let activeCategory = 'All';
    let query = '';

    function renderCategories() {
      categoriesEl.innerHTML = '';
      categories.forEach(cat => {
        const btn = document.createElement('button');
        btn.className = 'chip' + (cat === activeCategory ? ' active' : '');
        btn.textContent = cat;
        btn.setAttribute('aria-pressed', String(cat === activeCategory));
        btn.addEventListener('click', () => {
          activeCategory = cat;
          renderCategories();
          renderGrid();
        });
        categoriesEl.appendChild(btn);
      });
    }

    function getFiltered() {
      const q = query.trim().toLowerCase();
      return simsData.filter(s => {
        if (activeCategory !== 'All' && s.category !== activeCategory) return false;
        if (!q) return true;
        return s.title.toLowerCase().includes(q) || s.authors.toLowerCase().includes(q) || s.level.toLowerCase().includes(q) || s.category.toLowerCase().includes(q);
      });
    }

    function renderGrid() {
      const items = getFiltered();
      resultsHeading.textContent = items.length + ' simulations';
      gridEl.innerHTML = '';
      emptyState.style.display = items.length === 0 ? 'block' : 'none';

      items.forEach(s => {
        const card = document.createElement('article');
        card.className = 'card';
        card.innerHTML = `
          <img class="thumb" src="${s.thumbnail}" alt="${escapeHtml(s.title)} thumbnail" />
          <div class="card-body">
            <div>
              <h3 style="margin:0;font-size:16px">${escapeHtml(s.title)}</h3>
              <p class="meta" style="margin:6px 0 0 0">${escapeHtml(s.authors)} • ${escapeHtml(s.level)}</p>
            </div>
            <div class="card-foot">
              <div class="tag">${escapeHtml(s.category)}</div>
              <div style="display:flex;gap:8px;align-items:center;flex-wrap:wrap">
                <a class="open-link" href="${s.url}" target="_blank" rel="noreferrer">Open</a>
                <a class="github-link" href="https://github.com/phetsims" target="_blank" rel="noreferrer">GitHub</a>
              </div>
            </div>
          </div>`;
        gridEl.appendChild(card);
      });

      gridEl.querySelectorAll('.launch').forEach(btn => {
        btn.addEventListener('click', () => {
          const sim = simsData.find(x => x.id === btn.getAttribute('data-id'));
          if (sim) openModal(sim);
        });
      });
    }

    function openModal(sim) {
      modalRoot.innerHTML = `
        <div class="modal-backdrop" role="dialog" aria-modal="true" aria-label="Viewer for ${escapeHtml(sim.title)}">
          <div class="modal" role="document">
            <div class="modal-head">
              <div>
                <strong>${escapeHtml(sim.title)}</strong>
                <div class="muted" style="font-size:13px">${escapeHtml(sim.authors)} • ${escapeHtml(sim.level)}</div>
              </div>
              <div style="display:flex;gap:8px;align-items:center">
                <a href="${sim.url}" target="_blank" rel="noreferrer" style="font-size:13px">Open in new tab</a>
                <button id="closeModalBtn" style="padding:8px 10px;border-radius:8px;border:0;background:#f1f5f9;cursor:pointer">Close</button>
              </div>
            </div>
            <div class="modal-body">
              <iframe src="${sim.url}" title="${escapeHtml(sim.title)}" allowfullscreen></iframe>
            </div>
          </div>
        </div>`;
      modalRoot.setAttribute('aria-hidden', 'false');
      modalRoot.querySelector('.modal-backdrop').addEventListener('click', e => {
        if (e.target.classList.contains('modal-backdrop')) closeModal();
      });
      document.getElementById('closeModalBtn').addEventListener('click', closeModal);
      document.addEventListener('keydown', escHandler);
    }

    function closeModal() {
      modalRoot.innerHTML = '';
      modalRoot.setAttribute('aria-hidden', 'true');
      document.removeEventListener('keydown', escHandler);
    }

    function escHandler(e) {
      if (e.key === 'Escape') closeModal();
    }

    function escapeHtml(text) {
      if (!text) return '';
      return String(text).replace(/[&<>"']/g, m => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[m]));
    }

    searchInput.addEventListener('input', e => {
      query = e.target.value || '';
      renderGrid();
    });

    searchBtn.addEventListener('click', () => {
      query = searchInput.value.trim();
      renderGrid();
    });

    searchInput.addEventListener('keydown', e => {
      if (e.key === 'Enter') {
        query = searchInput.value.trim();
        renderGrid();
      }
    });

    filterToggleBtn.addEventListener('click', () => {
      const isHidden = categoriesEl.classList.toggle('hidden');
      filterToggleBtn.setAttribute('aria-pressed', String(!isHidden));
      filterToggleBtn.textContent = isHidden ? 'Show Filters' : 'Hide Filters';
    });
    // Set initial label based on visibility
    filterToggleBtn.textContent = categoriesEl.classList.contains('hidden') ? 'Show Filters' : 'Hide Filters';

    // Initialize app
    checkAuth();
  </script>
</body>

</html>
