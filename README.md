# Form Whisperer

Fill in any paper or PDF form by conversation instead of box by box.

Forms are a wall for many people: older people, new immigrants, people with low vision or a cognitive disability, and anyone facing a tax form in January. A form asks hundreds of questions in its own order and vocabulary. A person tells one story.

## טופס 101 בלי כאב ראש

בינואר כל שכיר בישראל ממלא טופס 101. מעלים את הטופס, עונים על כמה שאלות פשוטות בעברית, ומקבלים בדיוק מה לכתוב בכל משבצת, אילו נקודות זיכוי מגיעות לכם ומה לצרף. בלי לחכות למשאבי אנוש.

Every January, employees in Israel fill in tax form 101. Share the form, answer a few plain questions in Hebrew, and get exactly what to write in each box, which tax credit points you qualify for, and what to attach. It works the same way on any other form.

## Install

```
/plugin install form-whisperer --marketplace lironsher/form-whisperer
```

## What the skill does

Share a form with Claude (a PDF, a scan or a phone photo) and ask for help with it. Claude then:

1. **Reads the whole form first**, including the small print, with no template.
2. **Explains and asks.** It says what the form is for and what to have at hand, then asks one simple question at a time, in everyday words. One answer often settles a dozen boxes, and sections that do not apply are skipped.
3. **Finds what you are entitled to.** Benefits, exemptions and discounts hidden in the small print are surfaced as you answer, with what to attach for each.
4. **Hands it back.** A sheet of exactly what to write in each box, your entitlements, and the next steps in order: what to sign, what to attach, who to hand it to.

Everything happens in the conversation. The skill installs nothing, runs no code and sends nothing outside your Claude session.

## Limits

- It is not tax or legal advice. For anything the form does not settle, it tells you who decides.
- Signatures stay yours to do by hand.
- Very small or blurry photos are harder to read; a sharper photo helps.

## Related

A separate open-source web app that writes the answers onto the original form for printing lives in its own repository: https://github.com/lironsher/form-whisperer

## Privacy

The plugin collects nothing and sends nothing to any service. See the [Privacy policy](https://github.com/lironsher/form-whisperer-skill/blob/main/PRIVACY.md).

## License

MIT
