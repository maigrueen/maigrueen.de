<script>
export default {
  data() {
    return {
      job: true,
      project: true,
      cert: true,
    };
  },
};

// Timeline JS
/* (function () {
  "use strict";

  // define variables
  var items = document.querySelectorAll(".timeline li");

  // check if an element is in viewport
  // http://stackoverflow.com/questions/123999/how-to-tell-if-a-dom-element-is-visible-in-the-current-viewport
  function isElementInViewport(el) {
    var rect = el.getBoundingClientRect();
    return (
      rect.top >= 0 &&
      rect.left >= 0 &&
      rect.bottom <=
        (window.innerHeight || document.documentElement.clientHeight) &&
      rect.right <= (window.innerWidth || document.documentElement.clientWidth)
    );
  }

  function callbackFunc() {
    for (var i = 0; i < items.length; i++) {
      console.log("we are here");
      if (isElementInViewport(items[i])) {
        items[i].classList.add("in-view");
      }
    }
  }

  // listen for events
  window.addEventListener("load", callbackFunc);
  window.addEventListener("resize", callbackFunc);
  window.addEventListener("scroll", callbackFunc);
})(); */
</script>

<template>
  <section class="timeline">
    <button
      v-on:click="this.job = !this.job"
      v-bind:class="{ active: this.job }"
    >
      <i class="fal fa-briefcase"></i> Jobs anzeigen
    </button>
    <button
      v-on:click="this.project = !this.project"
      v-bind:class="{ active: this.project }"
    >
      <i class="fal fa-laptop-code"></i> Projekte anzeigen
    </button>
    <button
      v-on:click="this.cert = !this.cert"
      v-bind:class="{ active: this.cert }"
    >
      <i class="fal fa-file-certificate"> </i> Ausbildung anzeigen
    </button>
    <p v-if="!this.job && !this.project && !this.cert">
      Klick auf einen der Buttons, um Jobs, Projekte oder Ausbildung anzuzeigen.
    </p>

    <ul>
      <li v-show="job">
        <div>
          <time>05/2026 – heute</time><i class="fal fa-briefcase"></i>
          <em> Demicon, Senior Business Consultant: </em>
          <p class="intro">Prozessberatung und Einführung von Jira Service Management, von der Anforderungsaufnahme bis zur Schulung.</p>
          <ul class="punkte">
            <li>Das Service-Team (15 Personen) einer bekannten Verbraucherorganisation von Outlook auf Jira Service Management umgestellt. Das Team war anfangs skeptisch, inzwischen sind beide Bereiche live (10/2026 und 11/2026), und die Bearbeitung läuft sehr gut</li>
            <li>Damit das Team das System selbst trägt: Schulungskonzept mit über 60 Hilfeseiten, mehr als 10 Videos und sechs Schulungsterminen entwickelt und durchgeführt</li>
          </ul>
        </div>
      </li>
      <li v-show="project">
        <div>
          <time>2026</time><i class="fal fa-laptop-code"></i>
          <em> Webprojekt: Briefe-App, Vue.js, HTML, CSS: </em>
          <a href="https://briefe.maigrueen.de/" target="_blank"
            >Briefe – digitale Edition von Feldpostbriefen und Karten
            (1937–1944) mit Scans, Abschriften, Glossar, Karte und
            Zeitleiste</a
          >,
          <a
            href="https://github.com/maigrueen/maigrueen.de/tree/main/Briefe"
            target="_blank"
            >Repository</a
          >
        </div>
      </li>
      <li v-show="job">
        <div>
          <time>01/2024 – 04/2026</time><i class="fal fa-briefcase"></i>
          <em> Eficode GmbH, Senior Atlassian Consultant: </em>
          <p class="intro">Beratung zu ITIL-Prozessen, agilen Methoden und Prozessoptimierung; Workshops, Lösungsdesign und Projektleitung.</p>
          <ul class="punkte">
            <li>Serviceware bei einem Versicherer durch Jira Service Management abgelöst: Migration für 250 Agents, in einem Umfeld mit ständig wechselnden Anforderungen und vielen Beteiligten. Der Change-Prozess ging live</li>
            <li>Das Workshop-Format „Knowledge Safety Net“ selbst entwickelt und durchgeführt: Wissen in Confluence so strukturieren und aktuell halten, dass auch KI-Assistenten es finden (Wissensquellen, Informationsarchitektur, Seitentypen und Labels, Verantwortlichkeiten und Lebenszyklus von Inhalten)</li>
          </ul>
        </div>
      </li>
      <li v-show="cert">
        <div>
          <time>2023</time><i class="fal fa-file-certificate"></i>
          <em> Cloud Organization Admin Certification, Atlassian: </em> Atlassian-Cloud-Produkte über mehrere Cloud-Sites hinweg administrieren.
        </div>
      </li>
      <li v-show="cert">
        <div>
          <time>2023</time><i class="fal fa-file-certificate"></i>
          <em> Certified Jira Service Project Manager, Atlassian: </em> Jira Service Management verwalten, anpassen und konfigurieren.
        </div>
      </li>
      <li v-show="cert">
        <div>
          <time>2023</time><i class="fal fa-file-certificate"></i>
          <em> Certified Jira Administrator for Cloud, Atlassian: </em> Jira über die Benutzeroberfläche verwalten, anpassen und konfigurieren und dabei Performance, Skalierbarkeit und laufende Verwaltbarkeit sicherstellen.
        </div>
      </li>
      <li v-show="cert">
        <div>
          <time>2023</time><i class="fal fa-file-certificate"></i>
          <em> ITIL 4 Foundation, PeopleCert: </em> Durchgängiges Betriebsmodell für Entwicklung, Bereitstellung und kontinuierliche Verbesserung technologiegestützter Produkte und Services.
        </div>
      </li>
      <li v-show="cert">
        <div>
          <time>2023</time><i class="fal fa-file-certificate"></i>
          <em> Certified in Managing Jira Projects for Cloud, Atlassian: </em> Jira Software für team- und unternehmensverwaltete Scrum- und Kanban-Projekte konfigurieren und automatisieren.
        </div>
      </li>
      <li v-show="job">
        <div>
          <time>02/2023 – 12/2023</time><i class="fal fa-briefcase"></i>
          <em> brainbits GmbH, Atlassian Consultant: </em>
          <p class="intro">Workshops, Anforderungsaufnahme und Lösungsdesign; Konfiguration von Jira Software und Jira Service Management, System-Audits und Cloud-Migrationen.</p>
          <ul class="punkte">
            <li>Intranet-Konzept für eine Kundin: Inhalte analysiert, Bereichs- und Stichwortstruktur entworfen und Ideen für langfristige Pflegeprozesse erarbeitet</li>
          </ul>
        </div>
      </li>
      <li v-show="cert">
        <div>
          <time>2022</time><i class="fal fa-file-certificate"></i>
          <em> Change Management Specialist, Management &amp; Strategy Institute: </em> Veränderungen im Unternehmensumfeld umsetzen.
        </div>
      </li>
      <li v-show="project">
        <div>
          <time>2022</time><i class="fal fa-laptop-code"></i>
          <em>
            Webprojekt: Anpassung Period Tracker und persönliches Dashboard,
            Google Sheets, Golang, HTML, CSS:
          </em>
          Den
          <a
            href="http://www.alizaaufrichtig.com/period-tracker"
            target="_blank"
            >Period Tracker von Aliza Aufrichtig</a
          >
          angepasst und daraus eine kleine Progressive Web App gebaut, damit das
          tägliche Tracking so einfach wie möglich ist. Dazu ein Dashboard, das
          über die Google-Sheets-API eine Datenübersicht im Webbrowser eines
          E-Book-Readers zeigt.
          <a
            href="https://github.com/maigrueen/maigrueen.de/tree/main/PeriodTracker"
            target="_blank"
            >Repository PWA Tracker</a
          >,
          <a
            href="https://github.com/maigrueen/maigrueen.de/tree/main/Dashboard"
            target="_blank"
            >Repository Dashboard</a
          >
        </div>
      </li>
      <li v-show="job">
        <div>
          <time>03/2022 – 12/2022</time><i class="fal fa-briefcase"></i>
          <em> netzkontor nord gmbh, Prozessmanagerin: </em>
          <p class="intro">Prozessanalyse und -optimierung, Standards für das Prozessmanagement, Administration von Jira, Confluence und JobRouter.</p>
          <ul class="punkte">
            <li>Einkaufs- und Finanzprozesse papierlos in JobRouter abgebildet und dafür erstmals Einkaufsregeln mit den Fachbereichen festgelegt</li>
            <li>Confluence neu aufgesetzt, Inhalte aufgeräumt und Basis-Schulungen gegeben, damit sich die Mitarbeitenden trauen, selbst Inhalte anzulegen</li>
          </ul>
        </div>
      </li>
      <li v-show="project">
        <div>
          <time>2022</time><i class="fal fa-laptop-code"></i>
          <em> Webprojekt: Affirmations App, JavaScript, HTML, CSS: </em>
          Konzept, Entwicklung und Design.
          <a href="https://affirmations.maigrueen.de" target="_blank">
            Progressive Web App, die zufällige Affirmationen für jeden Tag
            zeigt</a
          >,
          <a
            href="https://github.com/maigrueen/maigrueen.de/tree/main/Affirmations"
            target="_blank"
            >Repository</a
          >
        </div>
      </li>
      <li v-show="job">
        <div>
          <time>07/2021 – 02/2022</time><i class="fal fa-briefcase"></i>
          <em>
            IBM iX Berlin (ehemals Aperto), Digitalagentur, Senior Process and Quality Manager:
          </em>
          <p class="intro">Prozess- und Qualitätsmanagement mit Fokus auf Quote-to-Cash, Compliance-Tests und ISO 9001.</p>
          <ul class="punkte">
            <li>ERP-Auswahl koordiniert: rund 50 Beteiligte aus allen Fachbereichen, Kernteam von fünf Personen</li>
            <li>ISO-9001-Audit erfolgreich bestanden</li>
            <li>Organisationsweites Confluence-Intranet mit News und Prozessbeschreibungen regelmäßig bereinigt und aktuell gehalten</li>
          </ul>
        </div>
      </li>
      <li v-show="cert">
        <div>
          <time>09/2020 – 11/2021</time><i class="fal fa-file-certificate"></i>
          <em> ThePowerMBA, ThePower Business School: </em> Business Model
          Innovation, Leadership, Digital Marketing, Finance &amp; Accounting,
          HR &amp; Talent Management
        </div>
      </li>
      <li v-show="project">
        <div>
          <time>2021</time><i class="fal fa-laptop-code"></i>
          <em> Webprojekt: feelin’ </em>
          Konzept und Programmierung.
          <a href="https://feelin.maigrueen.de/" target="_blank"
            >feelin’ – anonyme Stimmungs-App für Workshops und Team-Sessions</a
          >
        </div>
      </li>
      <li v-show="cert">
        <div>
          <time>01/2020 – 01/2021</time><i class="fal fa-file-certificate"></i>
          <em> Next Generation Leader Programm, IBM iX Berlin: </em>
          Persönliche und Team-Leadership, Coaching, Business Storytelling
        </div>
      </li>
      <li v-show="cert">
        <div>
          <time>2018</time><i class="fal fa-file-certificate"></i>
          <em> ITIL v3 Foundation, AXELOS: </em> Grundkonzepte des Service
          Managements, die fünf Phasen des IT-Service-Managements, Rollen und
          Verantwortlichkeiten, Prozessmodell
        </div>
      </li>
      <li v-show="project">
        <div>
          <time>2018</time><i class="fal fa-laptop-code"></i>
          <em> Webprojekt: FTE-Chart-Planungs-App, JavaScript, HTML, CSS: </em>
          <a href="https://ftechart.maigrueen.de" target="_blank"
            >FTE Chart – visualisiert die Planung von Vollzeitäquivalenten</a
          >,
          <a href="https://github.com/maigrueen/FTEchart" target="_blank"
            >Repository</a
          >
        </div>
      </li>
      <li v-show="project">
        <div>
          <time>2018</time><i class="fal fa-laptop-code"></i>
          <em> Webprojekt: ToDo-Listen-App, JavaScript, HTML, CSS: </em>
          <a href="https://todo.maigrueen.de" target="_blank"
            >ToDo-Liste – speichert ToDos im lokalen Browser-Speicher</a
          >,
          <a href="https://github.com/maigrueen/ToDoList" target="_blank"
            >Repository</a
          >
        </div>
      </li>
      <li v-show="job">
        <div>
          <time>05/2017 – 06/2021</time><i class="fal fa-briefcase"></i>
          <em>
            IBM iX Berlin (ehemals Aperto), Digitalagentur, Technische Projektmanagerin / Service Managerin:
          </em>
          <p class="intro">Projektmanagement, Controlling und technische Beratung für digitale Projekte; Service Management für das Systems-Engineering-Team.</p>
          <ul class="punkte">
            <li>Support-KPIs im Service Desk eingeführt, die erstmals zeigten, woran das Team arbeitet und wie schnell. Ergebnis: schnellere Bearbeitung und genauere Priorisierung</li>
            <li>Das monatliche Berichtsmeeting für etwa 120 Personen (2020) zu einer remote Workshop-Reihe mit Breakout-Sessions umgebaut, die auch Junior-Kolleg:innen leiteten. Über sechs Monate nahmen regelmäßig rund 80 Personen teil</li>
          </ul>
          <br />
          Auswahl an Projekten:
          <a href="https://www.bvg.de/" target="_blank">bvg.de</a>,
          <a href="https://www.idw.de/" target="_blank">idw.de</a>,
          <a href="https://www.dihk.de/" target="_blank">dihk.de</a>,
          <a href="https://www.baloise.ch/" target="_blank">baloise.ch</a>,
          <a href="https://www.bmvg.de/" target="_blank">bmvg.de</a>
        </div>
      </li>
      <li v-show="job">
        <div>
          <time>09/2015 – 04/2017</time><i class="fal fa-briefcase"></i>
          <em> event it AG, Projektleiterin IT: </em>
          <p class="intro">Teilnehmermanagement-Software: Entwicklung, Support und Betreuung bei Kundenveranstaltungen; Schnittstelle zwischen Kund:innen und Entwickler:innen.</p>
        </div>
      </li>
      <li v-show="job">
        <div>
          <time>12/2014 – 06/2015</time><i class="fal fa-briefcase"></i>
          <em> VDVO e. V., Eventmanagerin: </em>
          <p class="intro">Konzeption und Durchführung von Vorstandssitzungen, Konferenzen und Messeauftritten; Sponsoren-, Partner- und Mitgliederbetreuung.</p>
        </div>
      </li>
      <li v-show="job">
        <div>
          <time>07/2013 – 11/2014</time><i class="fal fa-briefcase"></i>
          <em> SWOP. Medien und Konferenzen, Projektmanagerin: </em>
          <p class="intro">Konzeption und Durchführung von Konferenzen und Roadshows im Hochschulbereich, inklusive Sponsorenakquise und Projektcontrolling.</p>
        </div>
      </li>
      <li v-show="job">
        <div>
          <time>2011 – 2012</time><i class="fal fa-briefcase"></i>
          <em> Universität Potsdam, Unterstützung der Geschäftsstelle des pearls • Potsdam Research Network: </em>
          <p class="intro">Geschäftsstelle des pearls • Potsdam Research Network: Büroorganisation, Mitarbeit an Förderanträgen (BMBF, DFG), Organisation von Veranstaltungen, Pflege von Homepage und Social Media.</p>
        </div>
      </li>
      <li v-show="job">
        <div>
          <time>08/2010 – 12/2012</time><i class="fal fa-briefcase"></i>
          <em> Technische Universität Berlin, Studentische Mitarbeiterin (Aufbau der Ingenieurfakultät für die Türkisch-Deutsche Universität Istanbul): </em>
          <p class="intro">Koordination des DAAD-geförderten Aufbaus der Ingenieurfakultät der Türkisch-Deutschen Universität Istanbul, inklusive Konzeption der Studiengänge und Workshops in Deutschland und der Türkei.</p>
        </div>
      </li>
      <li v-show="job">
        <div>
          <time>2009 – 2010</time><i class="fal fa-briefcase"></i>
          <em> Technische Universität Berlin, Mitarbeit bei der Entwicklung und Akkreditierung mathematisch-naturwissenschaftlicher Studiengänge: </em>
          <p class="intro">Entwicklung neuer Lehrkonzepte für die Mathematikausbildung, Erstellung von Modulkatalogen und Studienverlaufsplänen.</p>
        </div>
      </li>
      <li v-show="cert">
        <div>
          <time>04/2008 – 07/2013</time><i class="fal fa-file-certificate"></i>
          <em> Technische Universität Berlin, Studium (cand. B.Sc.): </em>
          Naturwissenschaften in der Informationsgesellschaft
        </div>
      </li>
    </ul>
  </section>
</template>

<style scoped>
.timeline > ul {
  background: var(--background-color);
  padding: 50px 0;
}

.timeline > ul > li {
  list-style-type: none;
  position: relative;
  width: 6px;
  margin: 0 auto;
  padding-top: 50px;
  background: var(--timeline);
}

.timeline > ul > li::after {
  content: "";
  position: absolute;
  left: 50%;
  bottom: 0;
  transform: translateX(-50%);
  width: 30px;
  height: 30px;
  border-radius: 50%;
  background: inherit;
  z-index: 1;
}

.timeline > ul > li > div {
  box-sizing: border-box;
  position: relative;
  bottom: 0;
  width: 400px;
  padding: 15px;
  background: var(--background-timeline);
}

.timeline > ul > li > div::before {
  content: "";
  position: absolute;
  bottom: 7px;
  width: 0;
  height: 0;
  border-style: solid;
}

.timeline > ul > li:nth-child(odd) > div {
  left: 45px;
}

.timeline > ul > li:nth-child(odd) > div::before {
  left: -15px;
  border-width: 8px 16px 8px 0;
  border-color: transparent var(--background-timeline) transparent transparent;
}

.timeline > ul > li:nth-child(even) > div {
  left: -439px;
}

.timeline > ul > li:nth-child(even) > div::before {
  right: -15px;
  border-width: 8px 0 8px 16px;
  border-color: transparent transparent transparent var(--background-timeline);
}

.intro {
  margin: 0;
}
.punkte {
  margin: 0.6rem 0 0;
  padding: 0 0 0 1.2em;
  text-align: left;
}
.punkte li {
  list-style: disc;
  margin: 0 0 0.35rem;
  line-height: 1.4;
}
time {
  display: block;
  font-size: 1.2rem;
  font-weight: bold;
  margin-bottom: 8px;
}

/* TIMELINE EFFECTS
–––––––––––––––––––––––––––––––––––––––––––––––––– */
/* 
.timeline > ul > li::after {
  transition: background 0.5s ease-in-out;
}

.timeline > ul > li.in-view::after {
  background: var(--background-timeline);
}

.timeline > ul > li > div {
  visibility: hidden;
  opacity: 0;
  transition: all 0.5s ease-in-out;
}

.timeline > ul > li:nth-child(odd) > div {
  transform: translate3d(200px, 0, 0);
}

.timeline > ul > li:nth-child(even) > div {
  transform: translate3d(-200px, 0, 0);
}

.timeline > ul > li.in-view div {
  transform: none;
  visibility: visible;
  opacity: 1;
} */

/* TIMELINE GENERAL MEDIA QUERIES
–––––––––––––––––––––––––––––––––––––––––––––––––– */

@media screen and (max-width: 900px) {
  .timeline > ul > li > div {
    width: 250px;
  }
  .timeline > ul > li:nth-child(even) > div {
    left: -289px;
    /*250+45-6*/
  }
}

@media screen and (max-width: 600px) {
  .timeline > ul > li {
    margin-left: 20px;
  }
  .timeline > ul > li > div {
    width: calc(100vw - 91px);
  }
  .timeline > ul > li:nth-child(even) > div {
    left: 45px;
  }
  .timeline > ul > li:nth-child(even) > div::before {
    left: -15px;
    border-width: 8px 16px 8px 0;
    border-color: transparent var(--background-timeline) transparent transparent;
  }
}

/* TIMELINE EXTRA/CLIP PATH STYLES
–––––––––––––––––––––––––––––––––––––––––––––––––– */
.timeline-clippy ul li::after {
  width: 40px;
  height: 40px;
  border-radius: 0;
}

.timeline-rhombus ul li::after {
  clip-path: polygon(50% 0%, 100% 50%, 50% 100%, 0% 50%);
}

.timeline-rhombus ul li div::before {
  bottom: 12px;
}

.timeline-star ul li::after {
  clip-path: polygon(
    50% 0%,
    61% 35%,
    98% 35%,
    68% 57%,
    79% 91%,
    50% 70%,
    21% 91%,
    32% 57%,
    2% 35%,
    39% 35%
  );
}

.timeline-heptagon ul li::after {
  clip-path: polygon(
    50% 0%,
    90% 20%,
    100% 60%,
    75% 100%,
    25% 100%,
    0% 60%,
    10% 20%
  );
}

.timeline-infinite ul li::after {
  animation: scaleAnimation 2s infinite;
}

@keyframes scaleAnimation {
  0% {
    transform: translateX(-50%) scale(1);
  }
  50% {
    transform: translateX(-50%) scale(1.25);
  }
  100% {
    transform: translateX(-50%) scale(1);
  }
}

/* TIMELINE FOOTER STYLES
–––––––––––––––––––––––––––––––––––––––––––––––––– */
/* .page-footer {
  position: fixed;
  right: 0;
  bottom: 20px;
  display: flex;
  align-items: center;
  padding: 5px;
  color: black;
  background: rgba(255, 255, 255, 0.65);
}

.page-footer a {
  display: flex;
  margin-left: 4px;
} */
</style>
