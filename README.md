# reposettle-daml

The Daml contracts of [RepoSettle](https://github.com/sugalivijaychari/reposettle): atomic DvP repo settlement on Canton.

> **Status:** early. The modules below land from milestone M1; build and test steps come with the first module.

## Modules (planned)

| Module | What it holds |
|---|---|
| `RepoSettle.Asset.Instrument` | T-bill reference data: ISIN, maturity, face value |
| `RepoSettle.Asset.Registry` | CIP-56 holdings, transfers and allocations for T-bills and cash |
| `RepoSettle.Repo.Proposal`, `RepoSettle.Repo.Trade` | The repo agreement, proposed by one side and accepted by the other |
| `RepoSettle.Repo.Settlement` | Opening and closing legs, each settled as one DvP through allocations |
| `RepoSettle.Margin.PriceMark`, `.MarginCall`, `.CloseOut` | Marking collateral to market, margin calls with deadlines, close-out |
| `RepoSettle.Repo.Substitution` | Swapping one T-bill for another during the trade |
| `RepoSettle.Report.RegulatorSummary` | Read-only trade summaries for an observer |

## Tests (planned)

Daml Script scenarios for every path, including:
- **Privacy:** a party that is not a stakeholder must not see a trade.
- **Atomicity:** if one leg cannot settle, neither does.
- **Failures:** a missed margin deadline, an insufficient allocation, a second attempt to settle the same leg.

## License

[Apache License 2.0](LICENSE)
