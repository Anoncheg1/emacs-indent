![melpazoid](https://github.com/Anoncheg1/emacs-indent/workflows/melpazoid/badge.svg)

# emacs-indent
Modified Emacs built-in indent.el that implement Indentation and completion by TAB key.

# files
indent.el - old replace

# Configuration
```elisp
(add-to-list 'load-path "/path/to/folder/emacs-indent")
(require 'indent-advices)
(indent-advices-activate)
```

For Python mode -- fix for region indentation:
```elisp
(defun my/python-set-indent-region-function ()
  (setq-local indent-region-function
              ;; #'indent-region-line-by-line
              #'indent-region-like-first-line))
(add-hook 'python-mode-hook #'my/python-set-indent-region-function)
```

# You may sponsor the author directly with cryptocurrencies

- BTC (Bitcoin) address: 1CcDWSQ2vgqv5LxZuWaHGW52B9fkT5io25

![BTC](https://raw.githubusercontent.com/Anoncheg1/public-share/refs/heads/main/BTC-1CcDWSQ2vgqv5LxZuWaHGW52B9fkT5io25.png)

- USDT (Tether TRX-TRON) address: TVoXfYMkVYLnQZV3mGZ6GvmumuBfGsZzsN

![BTC](https://raw.githubusercontent.com/Anoncheg1/public-share/refs/heads/main/USDT-TVoXfYMkVYLnQZV3mGZ6GvmumuBfGsZzsN.png)

- TON (Telegram) address: UQC8rjJFCHQkfdp7KmCkTZCb5dGzLFYe2TzsiZpfsnyTFt9D