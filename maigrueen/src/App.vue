<script setup>
import ThemeToggle from "./components/ThemeToggle.vue";
import Timeline from "./components/Timeline.vue";
import { onMounted, onBeforeUnmount, ref } from "vue";
import kontakt from "./content/kontakt.json";

// Zweite Ansicht "Impressum und Datenschutz" unter /#impressum, im selben Rahmen wie die Startseite
const recht = ref(false);
const aktualisieren = () => {
  recht.value = window.location.hash === "#impressum";
  window.scrollTo(0, 0);
};
onMounted(() => {
  aktualisieren();
  window.addEventListener("hashchange", aktualisieren);
});
onBeforeUnmount(() => window.removeEventListener("hashchange", aktualisieren));
</script>

<template>
  <div>
    <header>
      <img src="./assets/logo.png" alt="Logo: grünes Blatt in einem Kreis" />
      <ThemeToggle />
    </header>

    <main v-if="!recht">
      <h1>Moin!</h1>
      <p>
        Ich bin Astrid, lebe in Schleswig-Holstein und arbeite als Prozess- und
        Wissensmanagerin mit Fokus auf Atlassian. Ich übersetze Ziele in klare
        Abläufe, automatisiere, was sich wiederholt, und mache mit Kennzahlen
        sichtbar, was wirkt. Am liebsten baue ich Systeme und Wissensbasen so,
        dass Teams sie selbst nutzen und weiterentwickeln, und plane Schulungen
        deshalb immer von Anfang an mit ein.
        <br />
        <br />

        tl;dr: Ich mache meine Umgebung jeden Tag ein kleines bisschen besser –
        und ich möchte, dass es den Menschen um mich herum leichtfällt, das
        auch zu tun.
      </p>

      <h3>Das kann ich gut</h3>
      <ul class="staerken">
        <li>
          <strong>Klarheit schaffen, wo vorher keine war:</strong> von
          Einkaufsregeln bis zu Kennzahlen, die die Arbeit eines Teams erstmals
          sichtbar machen
        </li>
        <li>
          <strong>Menschen befähigen, Dinge selbst zu können:</strong>
          Schulungen gehören bei mir zu jedem Projekt
        </li>
        <li>
          <strong>Systeme bauen, die andere gern nutzen:</strong> Formulare,
          Workflows und Automatisierungen, die bis heute laufen
        </li>
        <li>
          <strong>Wissen strukturieren und aktuell halten:</strong>
          Confluence-Intranets, Informationsarchitektur, Pflegeprozesse
        </li>
        <li>
          <strong>Übersetzen und moderieren:</strong> zwischen Fachbereichen, IT
          und Management, auch remote und mit großen Gruppen
        </li>
      </ul>

      <h3>Kontakt</h3>
      <a href="mailto:astrid@maigrueen.de">Schreib mir</a> oder
      <a href="https://www.linkedin.com/in/deichmann">finde mich auf LinkedIn</a> oder
      <a href="https://github.com/maigrueen">finde mich auf GitHub</a>

      <h3>Meine Grundwerte</h3>
      <p>Autonomie, Transparenz, Neues lernen – das sind meine großen Drei.
        <br>

        Falls du deine eigenen Werte herausfinden möchtest, findest du hier eine schnelle Methode: <a href="https://einguterplan.de/werte/">Werte-Onlinetest von einguterplan.de</a></p>

      <h3>Tools, mit denen ich gern arbeite</h3>
      <p>
        Jira, Jira Service Management, Confluence, Asana, Trello, BPMN 2.0
        (Blueworks Live, JobRouter), Jira Automation, ScriptRunner, Claude,
        Slack, Google Tabellen, Excel, Google Workspace
      </p>

      <h3>Sprachen</h3>
      <p>Deutsch (Muttersprache), Englisch (B2)</p>
      <p>Web: HTML, CSS, JavaScript (Vanilla, Vue.js), SQL, PHP</p>

      <h3>Werdegang</h3>
      <Timeline />
    </main>
    <main v-else>
      <h1>Impressum und Datenschutz</h1>

      <h2>Impressum</h2>
      <h3>Angaben gemäß § 5 DDG</h3>
      <p>
        {{ kontakt.name }}<br />
        <template v-for="zeile in kontakt.anschrift" :key="zeile">{{ zeile }}<br /></template>
      </p>
      <h3>Kontakt</h3>
      <p>E-Mail: <a :href="'mailto:' + kontakt.email">{{ kontakt.email }}</a></p>
      <h3>Verantwortlich für den Inhalt nach § 18 Abs. 2 MStV</h3>
      <p>{{ kontakt.name }}, Anschrift wie oben</p>

      <h2>Datenschutz</h2>
      <h3>Wer ist verantwortlich?</h3>
      <p>
        {{ kontakt.name }}, Anschrift und Kontakt siehe oben.<br />
        E-Mail: <a :href="'mailto:' + kontakt.email">{{ kontakt.email }}</a>
      </p>

      <h3>Was passiert, wenn du die Seite besuchst?</h3>
      <p>
        Die Seite wird auf einem eigenen Server betrieben. Beim Aufruf speichert der Webserver in Protokolldateien
        (Logs) automatisch die IP-Adresse, Datum und Uhrzeit, die aufgerufene Adresse, den Antwortcode und die
        Browser-Kennung. Das ist technisch nötig, um die Seite auszuliefern und Missbrauch abzuwehren (Art. 6 Abs. 1
        lit. f DSGVO). Die Logs werden {{ kontakt.logDauer }} gespeichert und dann gelöscht. Eine Auswertung zu
        Werbe- oder Statistikzwecken findet nicht statt.
      </p>
      <p>
        Es gibt keine Cookies, keine Analyse- oder Werbedienste und keine eingebundenen Inhalte von Dritten. Schriften
        und Symbole werden von meinem eigenen Server geladen.
      </p>

      <h3>Einstellung für Hell oder Dunkel</h3>
      <p>
        Wenn du zwischen hellem und dunklem Erscheinungsbild wechselst, merkt sich dein Browser die Auswahl lokal
        (Local Storage). Diese Information bleibt auf deinem Gerät und wird nicht an mich übertragen.
      </p>

      <h3>Kontakt per E-Mail</h3>
      <p>
        Wenn du mir schreibst, verarbeite ich deine Nachricht und deine E-Mail-Adresse, um zu antworten
        (Art. 6 Abs. 1 lit. b oder f DSGVO). Ich lösche sie, sobald die Anfrage erledigt ist und keine gesetzlichen
        Aufbewahrungspflichten entgegenstehen.
      </p>

      <h3>Links zu anderen Seiten</h3>
      <p>
        Die Seite verlinkt auf LinkedIn, GitHub und weitere Seiten. Diese Angebote sind nicht eingebunden. Erst wenn du
        einen Link anklickst, verlässt du meine Seite, und es gelten die Datenschutzbestimmungen des jeweiligen
        Anbieters.
      </p>

      <h3>Deine Rechte</h3>
      <p>
        Du hast das Recht auf Auskunft, Berichtigung, Löschung, Einschränkung der Verarbeitung und Widerspruch
        (Art. 15 bis 21 DSGVO). Du kannst dich außerdem bei einer Datenschutz-Aufsichtsbehörde beschweren, zum
        Beispiel beim Unabhängigen Landeszentrum für Datenschutz Schleswig-Holstein.
      </p>
    </main>
    <footer>
      <a v-if="!recht" href="#impressum">Impressum und Datenschutz</a>
      <a v-else href="#start">Zurück zur Startseite</a>
    </footer>
  </div>
</template>

<style>
@import "./assets/base.css";
@import "./assets/fontawesome-pro-5.15.4-web/css/fontawesome.css";
@import "./assets/fontawesome-pro-5.15.4-web/css/light.css";

header {
  display: flex;
  flex-direction: row;
  justify-content: space-between;

  margin-top: 5%;
  margin-bottom: 5%;
}

.staerken {
  padding-left: 1.2em;
}
.staerken li {
  list-style: disc outside;
  margin-bottom: 0.6rem;
}

footer {
  margin: 4rem 0 2rem;
  padding-top: 1.5rem;
  border-top: 1px solid var(--btn-color-border);
  font-size: 1.3rem;
}
</style>
