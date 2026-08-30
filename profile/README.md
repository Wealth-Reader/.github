<p align="center">
  <a href="https://www.wealthreader.com/"><img src="https://www.wealthreader.com/wr-favicon.svg" width="96" alt="Wealth Reader"></a>
</p>

<h1 align="center">Wealth Reader</h1>

<p align="center"><strong>The API for those who choose to know.</strong><br>
Read-only bank aggregation: accounts, transactions, cards, loans and <em>investment portfolios</em> from banks, brokers and asset managers in 61 countries. PSD2 and non-PSD2, one normalised JSON schema.</p>

<p align="center">
  <a href="https://www.wealthreader.com/docs/en/introduction/">Docs</a> ·
  <a href="https://www.wealthreader.com/api-reference/en/">API reference</a> ·
  <a href="https://www.wealthreader.com/supported-entities/">Supported institutions</a> ·
  <a href="https://help.wealthreader.com/">Support</a> ·
  <a href="https://www.wealthreader.com/en/pricing/">Get an API key</a>
</p>

---

### What you get

| Product types | Channels | Trust |
|---|---|---|
| accounts · portfolios · cards · loans · deposits · receipts · leases · insurances · factoring · confirming · properties · invoices · files (Norma 43 / 19) | PSD2 regulatory APIs **and** non-PSD2 (richer data: portfolio composition, ISIN, holder verification) | ISO 27001 (AENOR) · registered with Banco de España · Madrid, Spain |

Read-only. The API never initiates payments.

<p align="center"><img src="https://www.wealthreader.com/i/sellos-bde-aenor.svg" height="56" alt="Banco de España · AENOR ISO 27001"></p>

### Integrate in minutes

```html
<script>
const wr_conf = { operation_id: crypto.randomUUID(), entities_to_display: [], wait_full_response: true };
</script>
<iframe id="wr-iframe" title="Wealth Reader widget" width="100%" frameBorder="0" referrerpolicy="origin"></iframe>
<script src="https://widget.wealthreader.com/js/load.js"></script>
```

Data is POSTed to your callback URL. Refresh later with a token, without asking the user again. Test with users `MOCKDATA`, `MOCKOTP` and `MOCKLOGINKO`.

### Repositories

- **[wealthreader-api-docs](https://github.com/Wealth-Reader/wealthreader-api-docs)** — integration guide in 17 languages, OpenAPI 3 spec, error codes, `llms.txt` for AI agents.

### Contact

hola@wealthreader.com · support@wealthreader.com · [LinkedIn](https://www.linkedin.com/company/wealthreader) · +34 919 049 784
