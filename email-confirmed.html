<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>SnapTree — Email Confirmation</title>
    <style>
      :root {
        --primary: #228b22;
        --primary-dark: #1b6e1b;
        --primary-light: #ecfdf3;
        --primary-border: #bbf7d0;
        --text-primary: #0d132b;
        --text-secondary: #6b7280;
        --background: #f6f7fb;
        --surface: #ffffff;
        --border: #e5e7eb;
        --error: #dc2626;
        --error-light: #fee2e2;
      }

      * {
        box-sizing: border-box;
        margin: 0;
        padding: 0;
      }

      body {
        min-height: 100vh;
        display: flex;
        align-items: center;
        justify-content: center;
        padding: 24px 16px;
        background-color: var(--background);
        color: var(--text-primary);
        font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto,
          "Helvetica Neue", Arial, sans-serif;
        -webkit-font-smoothing: antialiased;
      }

      .card {
        width: 100%;
        max-width: 440px;
        background-color: var(--surface);
        border: 1px solid var(--border);
        border-radius: 24px;
        padding: 36px 28px;
        text-align: center;
        box-shadow: 0 8px 24px rgba(13, 19, 43, 0.08);
      }

      .brand {
        display: inline-flex;
        align-items: center;
        gap: 10px;
        margin-bottom: 24px;
      }

      .brand-mark {
        width: 40px;
        height: 40px;
        border-radius: 12px;
        background-color: var(--primary-light);
        border: 1px solid var(--primary-border);
        display: flex;
        align-items: center;
        justify-content: center;
      }

      .brand-name {
        font-size: 22px;
        font-weight: 700;
        color: var(--text-primary);
        letter-spacing: -0.02em;
      }

      .status-badge {
        width: 64px;
        height: 64px;
        margin: 0 auto 20px;
        border-radius: 9999px;
        background-color: var(--primary-light);
        border: 1px solid var(--primary-border);
        display: flex;
        align-items: center;
        justify-content: center;
      }

      .status-badge.is-error {
        background-color: var(--error-light);
        border-color: #fecaca;
      }

      h1 {
        font-size: 24px;
        line-height: 1.3;
        font-weight: 700;
        margin-bottom: 12px;
        color: var(--text-primary);
      }

      .message {
        font-size: 15px;
        line-height: 1.6;
        color: var(--text-secondary);
        margin-bottom: 28px;
      }

      .btn-primary {
        display: block;
        width: 100%;
        padding: 15px 24px;
        border-radius: 16px;
        background-color: var(--primary);
        color: #ffffff;
        font-size: 16px;
        font-weight: 600;
        text-decoration: none;
        transition: background-color 0.15s ease;
      }

      .btn-primary:hover,
      .btn-primary:active {
        background-color: var(--primary-dark);
      }

      .hint {
        margin-top: 18px;
        font-size: 13px;
        line-height: 1.5;
        color: var(--text-secondary);
      }

      .footer {
        margin-top: 28px;
        padding-top: 18px;
        border-top: 1px solid var(--border);
        font-size: 12px;
        color: var(--text-secondary);
      }

      .footer span {
        color: var(--primary);
        font-weight: 600;
      }
    </style>
  </head>
  <body>
    <main class="card">
      <div class="brand">
        <div class="brand-mark" aria-hidden="true">
          <svg width="24" height="24" viewBox="0 0 24 24" fill="none">
            <path
              d="M12 21V11M12 11C12 7.5 15 4.5 19 4.5C19 8.5 16 11 12 11ZM12 13.5C12 10 9 7 5 7C5 11 8 13.5 12 13.5Z"
              stroke="#228B22"
              stroke-width="2"
              stroke-linecap="round"
              stroke-linejoin="round"
            />
          </svg>
        </div>
        <span class="brand-name">SnapTree</span>
      </div>

      <div id="status-badge" class="status-badge" aria-hidden="true">
        <svg
          id="status-icon-success"
          width="30"
          height="30"
          viewBox="0 0 24 24"
          fill="none"
        >
          <path
            d="M5 13L9 17L19 7"
            stroke="#228B22"
            stroke-width="2.5"
            stroke-linecap="round"
            stroke-linejoin="round"
          />
        </svg>
        <svg
          id="status-icon-error"
          width="30"
          height="30"
          viewBox="0 0 24 24"
          fill="none"
          style="display: none"
        >
          <path
            d="M12 8V12M12 16H12.01M12 21C16.9706 21 21 16.9706 21 12C21 7.02944 16.9706 3 12 3C7.02944 3 3 7.02944 3 12C3 16.9706 7.02944 21 12 21Z"
            stroke="#DC2626"
            stroke-width="2.2"
            stroke-linecap="round"
            stroke-linejoin="round"
          />
        </svg>
      </div>

      <h1 id="headline">Email Confirmed!</h1>
      <p id="message" class="message">
        Your SnapTree account is now verified. Return to the SnapTree app on
        your phone and tap <strong>Sign In</strong> to continue.
      </p>

      <a id="open-app-btn" class="btn-primary" href="snaptree://auth/callback">
        Open SnapTree App
      </a>

      <p id="hint" class="hint">
        Testing in Expo Go or viewing on a laptop? You can safely close this tab
        and sign in inside the app.
      </p>

      <div class="footer">
        Your tree <span>companion</span> · Sahyadri.ai
      </div>
    </main>

    <script>
      (function () {
        var searchParams = new URLSearchParams(window.location.search);
        var hashRaw = window.location.hash ? window.location.hash.slice(1) : "";
        var hashParams = new URLSearchParams(hashRaw);

        var errorCode =
          hashParams.get("error_code") ||
          hashParams.get("error") ||
          searchParams.get("error_code") ||
          searchParams.get("error");
        var errorDescription =
          hashParams.get("error_description") ||
          searchParams.get("error_description");
        var linkType = hashParams.get("type") || searchParams.get("type");

        var openBtn = document.getElementById("open-app-btn");
        if (openBtn) {
          var suffix =
            (window.location.search || "") + (window.location.hash || "");
          openBtn.href = "snaptree://auth/callback" + suffix;
        }

        if (errorCode || errorDescription) {
          var badge = document.getElementById("status-badge");
          var okIcon = document.getElementById("status-icon-success");
          var errIcon = document.getElementById("status-icon-error");
          var headline = document.getElementById("headline");
          var message = document.getElementById("message");

          if (badge) badge.classList.add("is-error");
          if (okIcon) okIcon.style.display = "none";
          if (errIcon) errIcon.style.display = "block";
          if (headline) headline.textContent = "Confirmation Link Issue";
          if (message) {
            message.textContent =
              errorDescription ||
              "This link has expired or was already used. Open SnapTree to sign in or request a fresh confirmation email.";
          }
          return;
        }

        if (linkType === "recovery") {
          var recoveryHeadline = document.getElementById("headline");
          var recoveryMessage = document.getElementById("message");
          if (recoveryHeadline) recoveryHeadline.textContent = "Link Verified";
          if (recoveryMessage) {
            recoveryMessage.textContent =
              "Return to the SnapTree app to complete your password reset.";
          }
        }
      })();
    </script>
  </body>
</html>
