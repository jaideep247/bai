# Architecture diagrams (D2)

Diagrams as code for the FS-CD Operations Suite. Each `.d2` file is the source and the `.svg` next to it is the rendered picture. Edit the `.d2`, then render again.

| Diagram | What it shows |
|---|---|
| `bai-layers.d2` | The three packages and their install order: ZCA_PARAM, then ZCA_OPS, then ZCD_OPS with its sub-packages |
| `bai-ebs-validation.d2` | One electronic bank statement validation run, from the job start to findings and alerts |
| `bai-payment-lifecycle.d2` | Where the suite watches the payment and file lifecycle, from SAP to PRISM to the bank and back |
| `bai-rap-apps.d2` | The RAP services and Fiori apps: draft configuration apps and read-only dashboards |

`_style.d2` holds the shared colours and shapes. Every diagram imports it.

## Render

Use D2 0.10.1 so the output stays the same from one machine to the next.

```
go install oss.terrastruct.com/d2@v0.10.1
cd docs/architecture/d2
for f in bai-*.d2; do d2 "$f" "${f%.d2}.svg"; done
```

Check a diagram without writing a file with `d2 validate bai-layers.d2`. Don't use `d2 play`, because it uploads the diagram to a public site.
