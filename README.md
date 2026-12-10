# Backstoa

The agentic back office of a small company, books first.

Backstoa keeps a company's books in a [Beancount](https://github.com/beancount/beancount) ledger under git. The bookkeeper sees the books as reports (trial balance, balance sheet, profit and loss, a journal with filters), enters entries through forms, and uploads invoices, receipts and bank statements that an agent turns into draft entries. Nothing enters the books until a person approves it, and every change is a commit that names who approved it.

Status: starting. The direction is in [docs/product.md](docs/product.md).

## Licence

MIT, see [LICENSE](LICENSE).
