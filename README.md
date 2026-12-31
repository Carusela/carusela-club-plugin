[![Carusela for Claude: Your club. One conversation.](assets/brand/social-preview.png)](https://carusela.com)

# הפלאגין של קרוסלה ל-Claude

מנהלים את הקהילה בקרוסלה בשיחה עם Claude: בונים קורסים, מעצבים את הקהילה, מגדירים מי רואה מה,
מקימים דפי מכירה, כותבים מיילים ומעבירים רשימות ותכנים מרב מסר ומ-Schooler.

**לא צריך להתקין את הפלאגין.** מחברים את קרוסלה ל-Claude פעם אחת, לפי [מדריך החיבור](https://carusela.com/docs/mcp),
וההנחיות מגיעות עם החיבור ומתעדכנות לבד. הפלאגין נשאר למי שכבר התקין אותו, והוא מביא היום את החיבור בלבד.

[English](#english)

## היה לך כבר הפלאגין הקודם?

הפלאגין הקודם נקרא `carusela`. מסירים אותו לפני ההתקנה, כדי שלא יהיו שני חיבורים לאותה קהילה.
ב-Claude Code כותבים `/plugin`, עוברים ללשונית **Installed**, בוחרים `carusela` ומסירים. ב-claude.ai מסירים
אותו מעמוד הפלאגינים. התוכן בקהילה לא משתנה. ייתכן שתתבקשו להתחבר שוב.

## התקנה ב-Claude Code

כותבים בתוך Claude Code, שורה אחרי שורה:

```
/plugin marketplace add Carusela/carusela-club-plugin
```

```
/plugin install carusela-club@carusela-club
```

ואז מתחברים, פעם אחת:

1. כותבים `/reload-plugins`, או פותחים את Claude Code מחדש.
2. כותבים `/mcp`, בוחרים את `carusela` ואז **Authenticate**.
3. בדפדפן שנפתח מתחברים עם חשבון קרוסלה שהקהילה שייכת לו, או שיש לו בה תפקיד צוות.
4. חוזרים ל-Claude וכותבים: "תראה לי את הקהילות שלי".

### להפעיל עדכונים אוטומטיים

ב-Claude Code העדכון האוטומטי כבוי כברירת מחדל בפלאגינים שמותקנים כך. כדי לקבל כל שיפור חדש:

1. כותבים `/plugin`.
2. עוברים ללשונית **Marketplaces** ובוחרים `carusela-club`.
3. מפעילים את העדכון האוטומטי (auto-update).

לעדכון ידני, מריצים בטרמינל את שתי השורות ואז פותחים את Claude Code מחדש:

```
claude plugin marketplace update carusela-club
```

```
claude plugin update carusela-club@carusela-club
```

## התקנה ב-claude.ai ובאפליקציה

1. פותחים את [עמוד הפלאגינים](https://claude.ai/customize/plugins).
2. בוחרים **Add** ואז **Add marketplace**, ומדביקים `Carusela/carusela-club-plugin`.
3. בוחרים **Carusela club** ולוחצים **Add**.
4. כשיוצאת גרסה חדשה, בתפריט של המאגר בוחרים **Check for updates**. אין צורך לתת גישה ל-GitHub.

בצ'אט וב-Cowork מחברים את הקהילה בלי הפלאגין, לפי
[מדריך החיבור](https://carusela.com/docs/mcp).

## מה אפשר לבקש

| מה רוצים | לדוגמה |
|---|---|
| להתחיל | "איפה אני עומד בקהילה ומה הצעד הבא?" |
| תוכן | "תבנה קורס מהסילבוס הזה" |
| עיצוב | "תשנה את צבעי הקהילה ותעלה לוגו" |
| גישה | "מי שבמסלול החינמי יראה רק את השיעור הראשון" |
| מכירה | "תקים דף מכירה עם אפסייל ודף תודה" |
| מיילים | "תכתוב סדרת מיילים להשקה" |
| מעבר לקרוסלה | "תעביר אותי מרב מסר" |
| בדיקה | "מה בקהילה לא נראה לחברים?" |
| המנטור | "תכוון את עוזר ה-AI שיענה מהחומר שלי" |

חלק מהפעולות עולות לאוויר מיד ומורגשות אצל החברים. הפירוט המלא של מה Claude יכול לקרוא, לשנות, לשלוח
ולמחוק, ומה קרוסלה שומרת, נמצא ב[הרשאות ומידע](plugins/carusela-club/README.md#what-your-account-can-do) (באנגלית).

[פרטיות](https://carusela.com/privacy) · [תנאים](https://carusela.com/terms) · תמיכה: support@carusela.com

---

## English

Run your [Carusela](https://carusela.com) club by talking to Claude: courses, design, access tiers,
sales pages and funnels, email, moving from Rav Messer and Schooler, and the club's AI mentor.

**You do not need this plugin.** [Connect Carusela to Claude](https://carusela.com/docs/mcp) once. The guides come with
the connection and stay current by themselves. The plugin stays for people who already installed it, and now
holds the connection alone.

### Moving from the older plugin

The older plugin is called `carusela`. Remove it first, so your club is not connected twice.
Your club's content is not affected; you may be asked to sign in again.

### Claude Code

```
/plugin marketplace add Carusela/carusela-club-plugin
```

```
/plugin install carusela-club@carusela-club
```

Then run `/reload-plugins` or restart Claude Code, run `/mcp`, choose `carusela` and **Authenticate**. Sign in
through the browser with the account that owns your club or has a team role there.

Automatic updates are off by default for plugins installed this way. Turn them on in `/plugin`,
under **Marketplaces**, `carusela-club`. To update by hand, run
`claude plugin marketplace update carusela-club` and then `claude plugin update carusela-club@carusela-club`
in a terminal, and restart Claude Code.

### claude.ai and the app

Open [Plugins](https://claude.ai/customize/plugins), choose **Add**, then **Add marketplace**, and enter
`Carusela/carusela-club-plugin`. Choose **Carusela club** and **Add**. For a new version,
choose **Check for updates** in the marketplace's menu; no GitHub access is needed. In chat and Cowork,
[connect Carusela](https://carusela.com/docs/mcp) without the plugin.

### Permissions and data

The [plugin README](plugins/carusela-club/README.md) says what Claude can read,
change, send and delete in your club, and what Carusela records.

### Contributing

[Open an issue](https://github.com/Carusela/carusela-club-plugin/issues) with what you asked Claude to do and
what you expected. Leave out tokens, member data and private club content. To change the plugin itself, see
[CONTRIBUTING.md](CONTRIBUTING.md).

MIT. See [LICENSE](LICENSE).
