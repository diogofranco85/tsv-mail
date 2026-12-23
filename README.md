# tsv-mail

SMTP submission and MIME composition using the public TSV standard library.

```ts
import { Mailer, SmtpTransport } from "./index"

const mailer = new Mailer(new SmtpTransport({ host: "smtp.example.org" }))
await mailer.send({ from: "billing@example.org", to: ["recipient@example.net"],
  subject: "Receipt", text: "Payment received.", html: "<p>Payment received.</p>" })
```

Grant `--allow-net=smtp.example.org:587` in the sending application. The default is mandatory STARTTLS; use `security: "tls"` for implicit TLS. Credentials go in `auth` and require verified TLS. A successful call means SMTP acceptance, not final delivery. A disconnect after DATA may leave delivery uncertain: the library does not retry automatically.

Pass binary attachments as `{ filename, contentType, data }`. `compose` builds the message without opening a socket. Inject a `MailTransport` into `Mailer` to test application code without a mail server.

Run `tsv test .` and `tsv build --lib index.tsv` from this directory. The test profile grants only loopback network access.
