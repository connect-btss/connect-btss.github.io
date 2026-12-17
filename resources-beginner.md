---
layout: page
title: Beginner Resources
full-width: true
---

<style>
/* INTRODUCTION / HERO SECTION */
.beginner-hero {
  background: #364362;
  color: #ffffff;
  padding: 48px 45px;
  border-radius: 16px;
  margin: 30px 0;
}

.beginner-label {
  display: inline-block;
  background: #FEC51D;
  color: #364362;
  font-size: 13px;
  font-weight: 700;
  letter-spacing: 1.5px;
  text-transform: uppercase;
  padding: 7px 14px;
  border-radius: 30px;
  margin-bottom: 18px;
}

.beginner-hero h1 {
  color: #ffffff;
  font-size: 38px;
  font-weight: 700;
  line-height: 1.2;
  margin: 0 0 18px 0;
}

.beginner-hero p {
  color: #ffffff;
  font-size: 18px;
  line-height: 1.7;
  max-width: 750px;
  margin-bottom: 25px;
}

.beginner-hero-link {
  display: inline-block;
  background: #FEC51D;
  color: #364362 !important;
  font-weight: 700;
  padding: 12px 20px;
  border-radius: 8px;
  text-decoration: none;
  transition: background 0.2s ease;
}

.beginner-hero-link:hover {
  background: #ffffff;
  color: #364362 !important;
  text-decoration: none;
}

.hero-content {
  max-width: 1800px;
  margin-left: auto;
  margin-right: auto;
  padding-left: 20px;
  padding-right: 20px;
}

/* Make the introduction responsive on smaller screens */
@media (max-width: 600px) {
  .beginner-hero {
    padding: 30px 24px;
  }

  .beginner-hero h1 {
    font-size: 29px;
  }

  .beginner-hero p {
    font-size: 16px;
  }
}

/* Main section headings */

.beginner-section-heading {
  background-color: #364362;
  color: #FFFFFF;
  padding: 16px 22px;
  border-radius: 10px;
  margin-bottom: 24px;
}

.beginner-section-heading h2 {
  color: #FFFFFF;
  font-size: 23px;
  font-weight: 700;
  margin: 0;
  line-height: 1.35;
}

/* Introduction to Big Team Science */
.bts-subsection {
  padding: 0 20px;
}

.bts-subheading {
  color: #364362;
  font-size: 1.35rem;
  font-weight: 700;
  margin: 0 0 12px 0;
}

.bts-description {
  color: #364362;
  line-height: 1.7;
  margin: 0 0 18px 0;
}

/* Big Team Science: examples across research fields */

.bts-fields-section {
  padding: 0 20px;
}

.bts-field-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 18px;
  margin-top: 18px;
}

.bts-field-card {
  background: #ffffff;
  border: 1px solid #dce3ef;
  border-top: 5px solid #0CA6D6;
  border-radius: 12px;
  padding: 22px 18px;
  text-align: center;
  box-shadow: 0 2px 7px rgba(54, 67, 98, 0.08);
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.bts-field-card p {
  margin: 0;
  color: #364362;
  line-height: 1.6;
}

.bts-field-card strong {
  display: block;
  margin-bottom: 6px;
  font-size: 1.1rem;
  color: #364362;
}

.bts-field-card a {
  color: #087fa5;
  text-decoration: underline;
}

.bts-field-card a:hover {
  color: #391F7B;
}

@media (max-width: 768px) {
  .bts-field-grid {
    grid-template-columns: 1fr;
  }
}

/* Open Science and its relationship to BTS */
.bts-os-section {
  margin-bottom: 40px;
}

.bts-os-content {
  display: flex;
  gap: 30px;
  align-items: center;
  flex-wrap: wrap;
  padding: 20px;
}

.bts-os-text {
  flex: 1 1 300px;
  min-width: 0;
}

.bts-os-description {
  color: #364362;
  line-height: 1.7;
  margin: 0 0 20px 0;
}

.bts-os-section a {
  color: #087fa5;
}

.bts-os-section a:hover {
  color: #391F7B;
}

.bts-os-resources {
  color: #364362;
  line-height: 1.6;
  background: #f4f7fb;
  border-left: 4px solid #0CA6D6;
  border-radius: 8px;
  padding: 14px 18px;
}

.bts-os-resources summary {
  cursor: pointer;
  font-weight: 700;
  color: #364362;
}

.bts-os-resources ul {
  padding-left: 20px;
  margin-bottom: 0;
}

.bts-os-resources li {
  margin-bottom: 14px;
}

.bts-os-resources li:last-child {
  margin-bottom: 0;
}

.bts-os-resources li p {
  margin: 4px 0 0 0;
}

.bts-os-image {
  flex: 1 1 250px;
  min-width: 0;
  text-align: center;
}

.bts-os-image img {
  display: block;
  width: 100%;
  max-width: 420px;
  height: auto;
  margin: 0 auto;
}

.bts-os-source {
  color: #68758c;
  font-size: 0.85rem;
  margin-top: 10px;
  font-style: italic;
}

@media (max-width: 768px) {
  .bts-os-content {
    gap: 20px;
    padding: 15px;
  }

  .bts-os-image {
    flex-basis: 100%;
  }
}

/* Challenges addressed by BTS and Open Science */
.bts-challenges-section {
  margin-bottom: 50px;
}

.bts-challenge-content {
  padding: 0 20px;
}

.bts-challenge-subsection {
  margin-bottom: 28px;
}

.bts-challenge-subsection h3 {
  color: #364362;
  font-size: 1.35rem;
  font-weight: 700;
  margin: 0 0 12px 0;
}

.bts-challenge-subsection p {
  color: #364362;
  line-height: 1.7;
  margin: 0 0 16px 0;
}

.bts-challenge-subsection > ul {
  padding-left: 22px;
}

.bts-challenge-subsection > ul > li {
  margin-bottom: 18px;
}

/* Challenges: nested subsections */
.bts-challenge-topic {
  margin: 24px 0 30px;
}

.bts-challenge-topic h3 {
  color: #0CA6D6;
  font-size: 1.2rem;
  font-weight: 700;
  margin: 0 0 10px;
}

.bts-challenge-topic p {
  color: #364362;
  line-height: 1.7;
  margin: 0 0 16px;
}

.bts-challenge-topic details {
  margin-top: 14px;
}

/* GETTING INVOLVED */
.bts-involvement-section {
  margin-bottom: 50px;
}

.bts-involvement-content {
  padding: 0 20px;
}

.bts-involvement-content p {
  color: #364362;
  line-height: 1.7;
  margin: 0 0 18px;
}

.bts-involvement-content > ul {
  color: #364362;
  line-height: 1.7;
  padding-left: 24px;
  margin: 0 0 22px;
}

.bts-involvement-content > ul > li {
  margin-bottom: 14px;
}

.bts-involvement-content > ul > li:last-child {
  margin-bottom: 0;
}

.bts-involvement-subheading {
  color: #364362;
  font-size: 1.35rem;
  font-weight: 700;
  margin: 28px 0 12px;
}

/* BENEFITS AND COSTS */
.bts-involvement-details {
  margin: 16px 0 24px;
}

.bts-involvement-details h4 {
  color: #364362;
  font-size: 1.1rem;
  font-weight: 700;
  margin: 24px 0 14px;
}

.bts-comparison {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 16px;
  margin: 16px 0 28px;
}

.bts-card {
  background: #fff;
  border: 1px solid #dce3ef;
  border-radius: 12px;
  padding: 20px;
  box-shadow: 0 2px 7px rgba(54,67,98,.08);
}

.bts-card h3 {
  color: #364362;
  font-size: 1.05rem;
  font-weight: 700;
  margin: 0 0 10px;
}

.bts-card p {
  color: #364362;
  line-height: 1.65;
  margin: 0;
}

.bts-benefit {
  border-top: 5px solid #0CA6D6;
}

.bts-cost {
  border-top: 5px solid #EC4801;
}

@media(max-width:768px) {
  .bts-comparison {
    grid-template-columns: 1fr;
  }
}

</style>

<!-- PAGE INTRODUCTION -->
<section class="beginner-hero">

  <div class="hero-content">

    <span class="beginner-label">BEGINNER RESOURCES</span>

    <h1>Getting started with Big Team and Open Science</h1>

    <p>
      Curious about Big Team Science and Open Science?
      This resource guide introduces the key concepts, explains why they matter, 
      and helps you explore ways to get involved. Whether you're a student, 
      trainee, researcher, or principal investigator, there's something here to 
      help you get started.
    </p>

    <a href="#introductiontoBTS" class="beginner-hero-link">
      Explore the resources &rarr;
    </a>

  </div>

</section>

> If you would like to suggest a resource for this list, please fill out our [CONNECT Big Team Science Resource form](https://airtable.com/appMCLqgWxKrCa1Ga/pagaHZD8u1pHS6FHm/form)

> Advanced resources coming soon!

<!--
> [View advanced resources]({{site.baseurl}}/resources-advanced)
-->

<div markdown="0" style="display: flex; gap:20px; align-items:flex-start; width:100%"> <!-- setting the page for sidebar and content -->
  <!--- SIDEBAR -->
  <aside class="side-index" style="flex:0 0 190px; min-width:0; margin-left:30px;">
    <h2>Contents</h2>
      <a href="#introductiontoBTS" class="sidebar-subheading">Introduction to BTS</a> 
      <a href="#WhatdoesBTSaddress" class="sidebar-subheading">
        What Challenges does BTS Respond to?
      </a>
        <ul>
          <li>
            <a href="#credibility"> Credibility </a>
          </li>
          <li>
            <a href="#generalizability"> Generalizability and 
            Representativeness </a>
          </li>
        </ul>
      <a href="#gettinginvolved" class="sidebar-subheading">
        How to Get Involved in BTS?
      </a>
        <ul>
          <li> 
            <a href="#thingstocheck">
              Things to Check and Consider Before Joining
            </a>
          </li>
          <li>
            <a href="#forstudents">
              For Students and Trainees Considering Joining
            </a>
          </li>
        </ul>
      <a href="#intrototools" class="sidebar-subheading">
        What are some common tools useful to BTS? 
      </a>
  </aside>

  <!-- PAGE CONTENT -->
  <main class="content" style="flex:1 1 0; min-width:0; max-width:1400px; margin:0 auto; box-sizing:border-box;">
  <!-- BIG TEAM SCIENCE -->
  <div id="introductiontoBTS">
    <div class="beginner-section-heading">
      <h2>What is Big Team Science (BTS)?</h2>
    </div>
    <p class="bts-description">
      Big Team Science (BTS) brings together large groups of researchers 
      to pool their expertise and resources around a shared research goal 
      <a href="https://royalsocietypublishing.org/rsos/article/10/6/230235/92248/How-to-build-up-big-team-science-a-practical-guide">[1]</a>,
      <a href="https://psycnet.apa.org/doiLanding?doi=10.1037%2Fcap0000216">[2]</a>. 
      By pooling expertise and resources, these collaborations can 
      undertake studies that may be difficult for a single research 
      team to conduct alone 
      <a href="https://royalsocietypublishing.org/rsos/article/10/6/230235/92248/How-to-build-up-big-team-science-a-practical-guide">[1]</a>,
      <a href="https://journals.sagepub.com/doi/10.1177/17456916221082970">[3]</a>,
      <a href="https://journals.sagepub.com/doi/10.1177/2515245918797607">[4]</a>.
      In psychology and related fields, BTS has grown alongside Open 
      Science as a complementary approach to addressing challenges 
      related to research credibility and generalizability
      <a href="https://psycnet.apa.org/doiLanding?doi=10.1037%2Fcap0000216">[2]</a>, 
      <a href="https://journals.sagepub.com/doi/10.1177/17456916221082970">[3]</a>,
      <a href="https://journals.sagepub.com/doi/10.1177/2515245918797607">[4]</a>
    </p> 
    <details class="bts-os-resources">
      <summary>Resources</summary>
      <ul>
        <li>
          <a href="https://www.nature.com/articles/d41586-022-00150-2" target="_blank">
            Building up Big Team Science <i>(Coles et al., 2022)</i>
          </a>
          <p>
            Provides an overview of BTS, as well as recommendations for
            expanding collaborative research.
          </p>
        </li>
        <li>
          <a href="https://doi.org/10.1177/17456916221082970" target="_blank">
            Benefits, Barriers, and Risks of Big Team Science
            <i>(Forscher et al., 2023)</i>
          </a>
          <i>(
            <a href="https://doi.org/10.31234/osf.io/2mdxh" target="_blank">Preprint</a>
          )</i>
          <p>
            This work highlights the importance of BTS and how it can
            propel research to tackle issues of reproducibility and
            transparency while also discussing its drawbacks.
          </p>
        </li>
      </ul>
    </details>
    <br>
  <!--- WHAT IS OS & BTS --->
  <h3 style="margin-bottom:10px; margin-top:0; color:#364362;">
  How does Open Science relate to BTS?
  </h3>
  <div id="whatisOS" style="display:flex; align-items:center; gap:30px;">
    <!-- IMAGE ON THE LEFT -->
    <div style="flex:0 0 20%; text-align:center;">
      <a href="https://science.gc.ca/site/science/en/open-science" target="_blank">
        <img
          src="https://science.gc.ca/site/science/sites/default/files/img/2022/OpenScienceLifeCycle-500x506.png"
          alt="Open Science Life Cycle. Circular diagram depicting four sequential 
          and cyclical broad categories of open science. Example practices from each 
          category appear in an outside ring. Source: Government of Canada.">
      </a>
      <p class="bts-os-source">
        Source:
        <a href="https://science.gc.ca/site/science/en/open-science" target="_blank">
          Government of Canada
        </a>
      </p>
    </div>
    <!-- DESCRIPTION ON THE RIGHT -->
    <div style="flex:1; min-width:0;">
      <p style="margin-top:0;">
        A concept that is related to, but differs from BTS, is OS. Open Science 
        (OS) refers to a method of conducting research in which practices, 
        processes, and results are transparent and accessible to the public
        <a href="https://science.gc.ca/site/science/en/open-science">[10]</a>.
        Open Science practices are commonly incorporated into BTS to support
        transparency, reproducibility, and collaboration across large,
        distributed research teams
        <a href="https://www.google.com/url?q=https://doi.org/10.1098/rsos.230235&sa=D&source=docs&ust=1793152546976917&usg=AOvVaw3BlziuQYZD5IKJyF2iz5Dx">[1]</a>,
        <a href="https://journals.sagepub.com/doi/10.1177/17456916221082970">[3]</a>.
      </p>
      <details class="bts-os-resources">
        <summary>Resources</summary>
        <ul>
          <li>
            <a href="https://science.gc.ca/site/science/en/open-science" target="_blank">
              What is Open Science? <i>(Government of Canada)</i>
            </a>
            <p>Defines open science, while offering an overview of its lifecycle 
            and influence on Canadian legislation.</p>
          </li>
          <li>
            <a href="https://www.springernature.com/gp/open-science/about/benefits" target="_blank">
              Benefits of Open Science <i>(Springer Nature)</i>
            </a>
            <p>Provides a concise list of the advantages of open science.</p>
          </li>
          <li>
            <a href="https://www.sciencedirect.com/science/article/pii/S0960982223006681" target="_blank">
              What are the Core Principles of OS? <i>(Bertram et al., 2023)</i>
            </a>
            <p>Offers examples for how open science can be implemented throughout 
            the research lifecycle.</p>
          </li>
        </ul>
      </details>
    </div>
  </div>
  <!--- What are the challenges --->
  <div id="WhatdoesBTSaddress" class="bts-challenges-section" style="margin-bottom:0;margin-top:20px">
    <div class="beginner-section-heading">
      <h2>What Challenges does BTS Respond to?</h2>
    </div>
    <div id="credibility" class="bts-challenge-subsection">
      <h3 style="margin-bottom:10px;margin-top:0;color:#364362;">
        Credibility
      </h3>
      <p>
        Credible research refers to research that is trusted, reliable, 
        and accurate. Transparency, replication, and reproducibility can 
        help researchers evaluate and strengthen that credibility.
      </p>
      <!-- SIDE-BY-SIDE CARDS -->
      <div style="display:flex; gap:20px; align-items:flex-start; width:100%;">
        <!-- TRANSPARENCY CARD -->
        <div id="transparency" class="card card-lighterblue"
             style="flex:1; min-width:0; padding:20px;margin-bottom:10px;">
          <h3 style="margin:0; color:#364362;">Transparency</h3>
          <p>
            Transparency makes research processes, decisions, and outputs
            more visible and accessible to others.
          </p>
          <details class="bts-os-resources" style="margin-bottom:10px;">
            <summary>
              Click to expand
            </summary>
            <div class="header-blue" style="margin-left: 30px; margin-top: 10px; 
              margin-bottom:10px;">
              <h3 style="margin-bottom:0;margin-top:0;color:#FFFFFF;">
                How to Make Your Research More Transparent?
              </h3>
            </div> <!--- closing blue header --->
            <ul style="margin-left:30px;">
              <li>
                <strong>Pregrestistration vs Registered Report</strong>
                <p>
                  Preregistration and Registered Reports offer several 
                  benefits to researchers and the scientific community 
                  by promoting transparency, methodological rigor, and 
                  research credibility. Both approaches help researchers 
                  clearly define their hypotheses, methods, and analyses 
                  in advance. Registered Reports provide researchers with 
                  early peer-review feedback and may offer in-principle 
                  acceptance, reducing publication uncertainty and making 
                  null findings more publishable. Below, an overview of 
                  distinctions between preregistration and registered 
                  reports is presented in a table:
                </p>
                <table>
                  <tr><th>Feature</th><th>Preregistration</th><th>Registered Reports</th>
                  </tr>
                  <tr><td><strong>What is it?</strong></td><td>A research plan written before data analysis (or data collection).</td><td>A publication format where the study proposal undergoes peer review before results are known.</td>
                  </tr>
                  <tr><td><strong>Main Goal</strong></td><td>Increase transparency and reduce QRPs.</td><td>Increase transparency and reduce publication bias by evaluating research by its hypotheses and methods over its outcomes.</td>
                  </tr>
                  <tr><td><strong>Publication Guarantee</strong></td><td>No publication guarantee.</td><td>“In-principle acceptance” if authors follow approved protocol.</td>
                  </tr>
                  <tr><td><strong>Where can it be submitted?</strong></td><td>Public repositories</td><td>Submitted directly to a journal that offers the Registered Report format.</td>
                  </tr>
                  <tr><td><strong>Typical Review Process</strong></td><td>No formal feedback.</td><td>Two-stage peer review: before and after data collection.</td>
                  </tr>
                  <tr><td><strong>Output</strong></td><td>Public preregistration document.</td><td>Peer-reviewed journal article.</td>
                  </tr>
                </table>
                <details class="bts-os-resources">
                  <summary><i>Resources</i></summary>
                  <br>
                    <ul>
                      <li><a href="https://www.cos.io/initiatives/prereg" target="_blank">Preregistration <i>(COS)</i></a><br>“...specifying your research plan in advance of your study and submitting it to a registry.” 
                      </li>
                      <li><a href="https://www.cos.io/initiatives/registered-reports" target="_blank">Registered Reports <i>(COS)</i></a><br>“...a publishing format that emphasizes the importance of the research question and the quality of methodology by conducting peer review prior to data collection.”
                      </li>
                      <li><a href="https://www.aje.com/arc/pre-registration-vs-registered-reports" target="_blank">What is the Difference Between Preregistration and Registered Reports? <i>(American Journal Experts)</i></a><br>Explains how preregistration and registered reports both serve as open science practices, while differing in their primary intentions.
                      </li>
                    </ul>
                </details>
                <br>
                <li><strong>FAIR Data</strong></li>
                    FAIR data is <b>F</b>indable, <b>A</b>ccessible, 
                    <b>I</b>nteroperable, and <b>R</b>eusable
                  <details class="bts-os-resources">
                    <summary><i>Resources</i></summary>
                      <ul>
                        <li><a href="https://www.go-fair.org/fair-principles/" 
                        target="_blank">FAIR Principles (GO FAIR) </a></li>
                        <li><a href="https://www.nature.com/articles/sdata201618" 
                        target="_blank"> The FAIR Guiding Principles for Scientific Data Management and Stewardship</a></li>
                      </ul>
                  </details>
                <br>
                <li><strong>Authorship / Contribution Reporting</strong></li>
                  <details class="bts-os-resources">
                    <summary><i>Resources</i></summary>
                      <ul>
                        <li><a href="https://credit.niso.org/" target="_blank">
                        CRediT (Contributor Roles Taxonomy)</a></li>
                        <li><a href="https://rollercoaster.shinyapps.io/tenzing/" 
                        target="_blank">tenzing: Documenting contributorship with CRediT</a></li>
                      </ul>
                  </details>
                <br>
                <li><strong>Collaboration Agreements</strong></li>
                    Collaboration agreements are documents that 
                    transparently outline the terms of a joint project
                  <details class="bts-os-resources">
                    <summary><i>Resources</i></summary>  
                      <ul>
                        <li><a href="https://guides.lib.vt.edu/teamscience/TeamCollaborationAgreements" target="_blank">Science of Team Science Resources for Collaboration Agreements</a> (Virginia Tech University Libraries)</li>
                        <li><a href="https://docs.google.com/document/d/10OBQvOG5A0h64Sr_JuSLCiF89LhCUP8xmKeUzrpyLHA/edit?tab=t.0" target="_blank">ManyBabies template</a></li>
                      </ul>
                  </details>
                </li>
              </ul>
          </details>
      </div>
      <!-- REPLICATION CARD -->
      <div id="replication" class="card card-lighterblue"
           style="flex:1; min-width:0; padding:20px;margin-bottom:10px">
          <h3 style="margin:0; color:#364362;">
            Replication and Reproducibility
          </h3>
          <p>
            Replication and reproducibility provide ways to evaluate
            the trustworthiness of scientific findings. Replication
            examines whether a finding can be observed again using new
            data, while reproducibility examines whether reported results
            can be regenerated from the original data and analytic workflow.
          </p>
          <details class="bts-os-resources" style="margin-bottom:10px;">
            <summary>
              Click to expand
            </summary>
              <div class="header-blue" style="margin-left: 30px; margin-top: 10px; 
              margin-bottom:10px;">
                <h3 style="margin-bottom:0;margin-top:0;color:#FFFFFF;"> 
                  What is the Replication Crisis?
                </h3>
              </div> <!--- closing header blue -->
              <p style="font-size: 16px;margin-left: 30px;">
                Replication of previous research designs allow 
                researchers to verify findings, and confirm the 
                reliability of previous studies. The replication 
                crisis refers to an issue in the scientific community, 
                where researchers are unable to replicate previous 
                studies’ results. This has led the scientific community 
                to question the reliability and validity of previous 
                research findings. 
              </p>
              <p style="font-size: 16px;margin-left: 30px;">
                Replication and reproducibility both play important 
                roles in strengthening confidence in scientific 
                research, but they address different questions and 
                differ in the data they use.
              </p>
              <details class="bts-os-resources">
                <summary style="margin-left: 30px;"><i>Resources</i></summary>
                  <ul style="margin-left: 30px;">
                    <li><a href="https://www.aje.com/arc/why-is-replication-in-research-important" target="_blank">Why is Replication in Research Important? (American Journal Experts)</a><br>
                      Describes the process of replication, and its 
                      importance in the scientific process.
                    </li>  
                    <li><a href="https://www.ebsco.com/research-starters/science/replication-crisis" target="_blank">The History of the Replication Crisis (Caffrey, 2024)</a><br>
                      Explains the origins of the replication crisis.
                    </li>
                    <li><a href="https://www.tandfonline.com/doi/epdf/10.1080/23743603.2019.1684822?needAccess=true" target="_blank">Implications of the Replication Crisis <i>(Anvari & Lakens, 2018)</i></a><br>
                      Explores the impact of the replication crisis 
                      on the public's trust in psychological science.
                    </li> 
                    <li><a href="https://pose.open.ubc.ca/open-research/open-workflows/reproducibility-and-replicability/" target="_blank">What is the Difference Between Replicability and Reproducibility? <i>(UBC)</i></a><br>
                      Differentiates replicability and reproducibility, 
                      by comparing how they utilize data sets.
                      <ul>
                        <li><a href="https://forrt.org/glossary/english/computational_reproducibility/" target="_blank">Computational Reproducibility <i>(FORRT)</i></a>
                        </li>
                        <li><a href="https://blog.ml.cmu.edu/2020/08/31/5-reproducibility/" target="_blank">More on reproducibility <i>(CMU ML Blog)</i></a>
                        </li>
                      </ul>
                    </li>
                  </ul>
              </details>
          </details>
        </div>
      </div>
      <div id="generalizability" class="bts-challenge-subsection">
        <h3 style="margin-bottom:0;margin-top:0;margin-bottom:10px;color:#364362;">
          Generalizability and Representativeness
        </h3>
        <p>
           Generalizability refers to the extent to which findings derived 
           from a sample apply beyond that sample. Representativeness 
           concerns the extent to which a sample reflects characteristics 
           of the population relevant to the research question.
        </p>
        <details class="bts-os-resources" style="margin-bottom:10px;">
          <summary style="margin-left: 30px;">
            Click to expand
          </summary>
            <div id="WEIRDresearch" class="header-blue" style="margin-left: 30px; 
            margin-top: 10px;margin-bottom:10px;">
              <h3 style="margin-bottom:0;margin-top:0;color:#FFFFFF;">
                Why has Research Historically Focused on WEIRD Populations?
              </h3>
            </div>
            <p style="font-size: 16px;margin-bottom:10px;margin-left:30px"> 
              Historically, research has oversampled North American University 
              students. Within the research community, this population is often 
              referred to using the ‘“WERID” acronym (Western, Educated, Industrialized, 
              Rich, Democratic). BTS challenges this, by involving a network of 
              individuals from across diverse locations.
            </p>
            <details style="margin-left:30px;margin-bottom:10px">
              <summary><i>Resources</i></summary>
                <ul style="margin-bottom:10px;">
                  <li><a href="https://www2.psych.ubc.ca/~henrich/pdfs/WeirdPeople.pdf" 
                  target="_blank">The Use of WEIRD Populations in Research 
                  <i>(Henrich et al., 2010)</i></a><br>
                    The original article exploring the overrepresentation 
                    of WEIRD subjects in social and behavioural science studies.
                  </li>  
                  <li><a href="https://static1.squarespace.com/static/548f2ae8e4b068057bfcc7de/t/5f8ef176a5d2aa0c5c57d783/1603203450448/Go+WILD%2C+Not+WEIRD+2020.pdf" target="_blank">Go WILD not WEIRD <i>(Newson et al., 2017)</i></a><br>
                    Offers a sampling approach known as WILD- Worldwide, 
                    In situ, local, diverse. This approach encourages 
                    a more representative and diverse sampling method, 
                    shifting reliance away from WEIRD populations.
                  </li>
                  <li><a href="https://www.psichi.org/blogpost/987366/480469/Has-Psychology-Gotten-Any-Less-WEIRD" target="_blank">Has Psychology Gotten Less WEIRD? <i>(Brass & Charlton, 2022)</i></a><br>
                    Explores the prevalence of WEIRD sampling in 
                    recent research, as well as an overview of 
                    literature exploring this sampling bias.
                  </li>
                </ul>
            </details>
        </details>
      </div> <!-- closing generalizability --->
    <br>
    <!---- closing challenges section --->
    <!--- getting involved in BTS --->
    <div id="gettinginvolved" class="bts-involvement-section">
      <div class="beginner-section-heading">
        <h2>Get Started with Big Team Science (BTS)</h2>
      </div>
    <div class="bts-involvement-content">
      <p> You do not need to start a new Big Team 
        Science project to get involved. Start by exploring existing collaborations 
        in your research area. Joining one can help you contribute to ongoing 
        research, gain experience with large-scale collaboration, strengthen 
        your Open Science skills, and connect with researchers who share your 
        interests 
          <a href="https://royalsocietypublishing.org/rsos/article/10/6/230235/92248/How-to-build-up-big-team-science-a-practical-guide">[1]</a>,
          <a href="https://journals.sagepub.com/doi/10.1177/17456916221082970">[3]</a>.
      </p>
      <p>Big Team Science initiatives differ in 
        how researchers can get involved. Some teams recruit by invitation 
        or based on specific expertise, while 
        others welcome collaborators across career stages, institutions, 
        disciplines, and locations. Even within open networks, individual projects 
        may accept new collaborators only at certain stages of the research process
        <a href="https://royalsocietypublishing.org/rsos/article/10/6/230235/92248/How-to-build-up-big-team-science-a-practical-guide">[1]</a>,
        <a href="https://doi.org/10.1177/2515245918797607">[4]</a>.
      </p>
      <details style="margin-bottom:20px;">
        <summary
          style="cursor:pointer; font-size:22px; font-weight:bold;
          color:#364362; padding:12px; border-radius:8px;"
          onmouseover="this.style.backgroundColor='#ffecb0'"
          onmouseout="this.style.backgroundColor='transparent'">
          Things to Check and Consider Before Committing
        </summary>
        <div style="padding:15px 20px;">
          <p>
            If you find a specific project or network that interests you, the 
            checklist below can help you decide whether, and how you or your 
            lab might participate:
          </p>
          <ul>
            <li>
                <strong>Is the project open to new collaborators?</strong>
                   Look at the project webpage, manual, or online community 
                  (e.g., Slack, Zulip) to learn more about its current status 
                  <a href="#">[18]</a>.
            </li>
            <li>
               <strong>What kinds of contributions are needed?</strong>
                  Look for opportunities to contribute, such as study design, 
                  materials development, translation, data collection, analysis, 
                  writing, or project coordination. Check the project’s participation 
                  guidelines, lab manual, or Collaboration Agreement to understand 
                  responsibilities, timelines, ethics requirements, and other 
                  expectations.
            </li>
            <li>
              <strong>How will my participation be recognized/remunerated?</strong>
                  Review the project’s authorship or contribution guidelines, 
                  including any Collaboration Agreement, to understand the 
                  minimum contribution required for authorship, how many authors 
                  may be included from each laboratory or group, and whether 
                  contribution levels affect author order. Other potential benefits 
                  of participation include training in areas such as Open Science 
                  workflows, opportunities to contribute to conference presentations 
                  or press releases, and networking. Some BTS projects also offer 
                  limited funding to participating laboratories, although this is less common.
            </li>
            <li>
              <strong>Are there any restrictions on using or presenting the work?</strong>
                Check policies on when and where you can present project 
                results, including for undergraduate projects, MA theses or 
                dissertations, or conduct secondary analyses and spin-off projects. 
                Look for any required permissions or conditions, including 
                restrictions while data collection is ongoing.
          </li>
          <li>
            <strong>Are there any additional expectations that apply to collaborators?</strong>
                Look for documents such as network mission and values statements, 
                codes of conduct, collaboration agreements, and governance or 
                membership guidelines to understand how the team operates and 
                what is expected of its members. Identify the project’s or 
                network’s underlying values, as these may shape how decisions 
                are made throughout the research process.
          </li>
          <li>
            <strong>How can I stay informed about future opportunities?</strong>
                Consider signing up for the network's mailing list, listserv, 
                or other communication channels (e.g., Slack, Zulip) to receive 
                announcements about new projects and opportunities to contribute.
          </li>
        </ul>
        <p> 
           Once you understand what the opportunity involves, it will be helpful 
          to weigh the potential benefits and costs of different roles and levels 
          of involvement before deciding whether and how you and/or your group 
          might participate<a href="https://doi.org/10.1177/17456916221082970">[2]</a>,
          <a href="https://doi.org/10.1037/cap0000216">[3]</a>.
        </p>
      </div>
    </details>
    <details style="margin-bottom:20px;">
    <summary
      style="cursor:pointer; font-size:22px; font-weight:bold;
      color:#364362; padding:12px; border-radius:8px;"
      onmouseover="this.style.backgroundColor='#ffecb0'"
      onmouseout="this.style.backgroundColor='transparent'">
      For PIs Considering Participation by their Lab
    </summary>
    <div style="padding:15px 20px;">
      <ul>
        <li>
          <strong> Consider whether the research question and approach align with 
            your (and your lab’s) interests and priorities. </strong>
        </li>
        <li>
          <strong> What can your lab realistically commit given the timeframe? </strong>
          <ul>
            <li> Consider the expertise and resources you could contribute, 
            including access to relevant participant populations, a feasible 
            recruitment target, and your ability to meet the project’s 
            data collection timeline or deadlines.
            </li>
            <li> Check staffing, equipment, participant payments, and 
            ethics requirements, alongside available project support.
            </li>
          </ul>
        </li>
        <li>
        <strong> How will your lab members be involved, benefited and supported? </strong>
            <ul>
              <li> Discuss students’ interests, availability, and supervision needs.
              </li>
              <li> Consider opportunities for learning, meaningful 
              participation, mentorship, and recognition, and whether the 
              work can support their research or degree requirements.
              </li>
              <li> Consider how responsibilities and credit will be 
              distributed among lab members, particularly when students 
              contribute substantially to the project.
              </li>
            </ul>
          </li>
          <li>
            <strong> Consider the benefits and costs of committing: </strong>
            <details class="bts-os-resources bts-involvement-details">
              <summary>Click here to learn more about benefits and costs</summary>
                Click here to learn more about benefits and costs
                <h4 style="margin-left: 30px;">
                    Potential Benefits
                  </h4>
                <div class="bts-comparison">
                  <div class="bts-card bts-benefit">
                    <h3>Expanding your reach</h3>
                    <p>
                      Contribute to research beyond the capacity of a single 
                      lab by drawing on larger, more diverse samples and broader 
                      methodological expertise to address questions across 
                      populations and contexts.
                    </p>
                  </div> <!--- closing card --->
                  <div class="bts-card bts-benefit">
                    <h3>Expand your network</h3>
                    <p>
                      Build connections with researchers beyond your usual 
                      disciplinary, institutional, and geographic networks, 
                      and learn from their perspectives and expertise.
                    </p>
                  </div> <!--- closing card --->
                  <div class="bts-card bts-benefit">
                    <h3> Strengthening skills</h3>
                    <p>
                      Develop methodological and open-science skills for yourself 
                      and your lab members while strengthening your lab’s research 
                      practices.
                    </p>
                  </div> <!--- closing card --->
                  <div class="bts-card bts-benefit">
                    <h3>Open Science Commitment</h3>
                    <p>
                      Model your commitment to Open Science and collaboration 
                      to your trainees.
                    </p>
                  </div> <!--- closing card --->
                  <div class="bts-card bts-benefit">
                    <h3>Recognition</h3>
                    <p>
                      Gain recognition for research contributions made by you 
                      and your lab members.
                    </p>
                  </div> <!--- closing card --->
                  <div class="bts-card bts-benefit">
                    <h3>Visibility</h3>
                    <p>
                     Increase the visibility of your lab and your trainees.
                    </p>
                  </div> <!--- closing card --->
                </div> <!--- closing card set --->
                <h4 style="margin-left: 30px;">
                  Potential costs and challenges
                </h4>
                <div class="bts-comparison bts-costs">
                  <div class="bts-card bts-cost">
                    <h3>Time and workload</h3>
                    <p>
                      Depending on the project and your lab’s role, participation 
                      may require additional <strong> time and resources </strong> 
                      for coordination (e.g., meetings to clarify procedures 
                      and timelines), documentation (e.g., recording local 
                      procedures and deviations from the shared protocol), 
                      and administrative and data-management tasks (e.g., ethics applications, 
                      formatting data to meet shared standards, and data submission). 
                      <strong>The workload may be difficult to predict and can 
                      exceed initial expectations. </strong>
                    </p>
                  </div> <!--- closing card --->
                  <div class="bts-card bts-cost">
                    <h3>A need to adapt</h3>
                    <p>
                      Participation will likely require adapting your lab’s 
                      usual procedures to align with shared protocols, data 
                      standards, and open-science practices, which also requires 
                      additional training, preparation, and ethical approval.
                    </p>
                  </div> <!--- closing card --->
                  <div class="bts-card bts-cost">
                    <h3>Understand the limits of independence</h3>
                    <p>
                      Individual labs may have less control over research 
                      questions, methods, and timelines than in independent 
                      projects. Large-team collaboration can also involve 
                      disagreements, uneven workloads and changing responsibilities.
                    </p>
                  </div> <!--- closing card --->
                  <div class="bts-card bts-cost">
                    <h3>Impact on students</h3>
                    <p>
                      Participation can reduce your/your students’ time for 
                      independent projects, and collaborative contributions may 
                      be valued differently in hiring, promotion, or funding 
                      evaluations.<strong> Recognition and credit within the collaboration 
                      may also vary depending on the project’s authorship and 
                      contribution policies. </strong>
                    </p>
                  </div> <!--- closing card --->
                  <div class="bts-card bts-cost">
                    <h3>Timeline</h3>
                    <p>
                      BTS projects may take several years to produce 
                      publications, with progress partly dependent on other 
                      collaborators. Joining early may offer more opportunities 
                      to shape or lead the work, but may also involve more work 
                      and a longer, less predictable commitment. Consider 
                      whether the timeline fits your lab’s research plans, 
                      students’ degree timelines, and career priorities, and 
                      whether your lab can sustain its commitment.
                    </p>
                  </div> <!--- closing card --->
                </div> <!--- closing card set --->
              </details>
          </li>
        </ul>
      </div>
      </details>
      <details style="margin-bottom:20px;">
        <summary
          style="cursor:pointer; font-size:22px; font-weight:bold;
          color:#364362; padding:12px; border-radius:8px;"
          onmouseover="this.style.backgroundColor='#ffecb0'"
          onmouseout="this.style.backgroundColor='transparent'">
          For Students and Trainees Considering Joining
        </summary>
        <div style="padding:15px 20px;">
        <ul>
          <li>
            <strong> What relevant skills do I have? </strong>
            Consider whether you have skills or experience in areas that would 
            be useful to the project, such as writing documentation, coding in 
            R, community building, or science communication.
          </li>
          <li>
            <strong> What skills do I want to develop? </strong>
            If you are developing a skill and want more practice, ask whether 
            there are opportunities to contribute with guidance or mentorship 
            from more experienced collaborators.
          </li>
          <li>
            <strong> Have I discussed it with my supervisor? </strong>
            Discuss potential benefits, expected workload, and fit with your 
            other research commitments. Clarify who would provide supervision 
            or mentorship and whether you would need lab resources or approval 
            to participate. If you hope to use the work toward your degree, 
            check both the project’s policies and your program’s requirements.
          </li>
          <li>
            <strong>Consider the benefits and costs of committing</strong>
            Joining a BTS groups can pose several potential benefits and costs 
            that are important for you to consider before joining.
            <details class="bts-os-resources bts-involvement-details">
          <summary>Click here to learn more about benefits and costs</summary>
            Click here to learn more about benefits and costs
            <h4 style="margin-left: 30px;">
                Potential Benefits
            </h4>
            <div class="bts-comparison">
              <div class="bts-card bts-benefit">
                <h3>Build research skills</h3>
                <p>
                  Contribute to a large collaborative study, tackle questions
                  beyond the scope of one lab, and develop new research skills
                  and open-science practices.
                </p>
              </div> <!--- closing card --->
              <div class="bts-card bts-benefit">
                <h3>Expand your network</h3>
                <p>
                  Learn from researchers across disciplines and cultures,
                  connect with peers and mentors, and build relationships
                  that may lead to future collaborations.
                </p>
              </div> <!--- closing card --->
              <div class="bts-card bts-benefit">
                <h3>Gain recognition</h3>
                <p>
                  Build a record of your research contributions and,
                  depending on your contributions and the project's policies,
                  potentially earn authorship or develop a thesis, dissertation,
                  or related research project.
                </p>
              </div> <!--- closing card --->
              <div class="bts-card bts-benefit">
                <h3>Grow as a researcher</h3>
                <p>
                  Gain experience working in a large research team, build
                  confidence and a sense of belonging in the research community,
                  and prepare to take on greater responsibility or lead a BTS
                  project or subproject in the future.
                </p>
              </div> <!--- closing card --->
            </div> <!--- closing card set --->
            <h4 style="margin-left: 30px;">
              Potential costs and challenges
            </h4>
            <div class="bts-comparison bts-costs">
              <div class="bts-card bts-cost">
                <h3>Time and workload</h3>
                <p>
                  BTS participation requires time alongside coursework,
                  degree requirements, and independent research. Learning
                  unfamiliar methods and workflows can add to your workload,
                  which may be greater than you initially expect.
                </p>
              </div> <!--- closing card --->
              <div class="bts-card bts-cost">
                <h3>Plan for longer timelines</h3>
                <p>
                  Publications and other CV-worthy outputs may take several
                  years to emerge. Joining early can offer more opportunities
                  to learn and gain research experience, but may also involve
                  a longer and less predictable commitment. Consider how the
                  project's timeline aligns with your degree plans, graduation
                  requirements, and application deadlines.
                </p>
              </div> <!--- closing card --->
              <div class="bts-card bts-cost">
                <h3>Understand the limits of independence</h3>
                <p>
                  Research questions and methods may already be established,
                  leaving less room to influence project decisions. Project
                  policies may also determine when you can access data,
                  present findings, or pursue follow-up research.
                </p>
              </div> <!-- closing card -->
            </div> <!-- closing costs card set -->
            </details>
          </li>
        </ul>
      </div>
    </details>
    <details style="margin-bottom:20px;">
        <summary
          style="cursor:pointer; font-size:22px; font-weight:bold;
          color:#364362; padding:12px; border-radius:8px;"
          onmouseover="this.style.backgroundColor='#ffecb0'"
          onmouseout="this.style.backgroundColor='transparent'">
          Examples of Where to Start / Get Involved
        </summary>
        <div style="padding:15px 20px;">
        <p>
          Explore these established collaborative research projects to learn
          more about their work and find opportunities to get involved.
        </p>
        <ul>
          <li>
    </div> <!-- closing bts-involvement-content -->
  </div> <!-- closing gettinginvolved -->
  <!-- EXAMPLES OF WHERE TO START / GET INVOLVED -->
  <div id="bts-examples" style="margin-top:30px;">
    <h3>Examples of Where to Start / Get Involved</h3>
    <p>
      Explore these established collaborative research projects to learn
      more about their work and find opportunities to get involved.
    </p>
    <div style="display:grid; grid-template-columns:repeat(2, minmax(0, 1fr)); gap:15px; width:100%;">
      <!-- MANYBABIES -->
      <div style="padding:18px; background:#E8F7FC; border:1px solid #F0E7C5; border-radius:10px;">
        <h4 style="margin-top:0; color:#364362;">ManyBabies</h4>
        <p style="margin-bottom:0;">
          <a href="https://manybabies.org/get_involved/" target="_blank">Get Involved</a> ·
          <a href="https://manybabies.org/projects/" target="_blank">Projects</a> ·
          <a href="https://manybabies.org/authorship/" target="_blank">Authorship Guidance</a> ·
          <a href="https://manybabies.org/code_of_conduct/" target="_blank">Code of Conduct</a> ·
          <a href="https://docs.google.com/document/d/10OBQvOG5A0h64Sr_JuSLCiF89LhCUP8xmKeUzrpyLHA/edit?tab=t.0" target="_blank">Collaboration Agreement</a>
        </p>
      </div>
      <!-- MANYBIRDS -->
      <div style="padding:18px; background:#E8F7FC; border:1px solid #F0E7C5; border-radius:10px;">
        <h4 style="margin-top:0; color:#364362;">ManyBirds</h4>
        <p style="margin-bottom:0;">
          <a href="https://themanybirds.com/studies" target="_blank">Studies</a> ·
          <a href="https://themanybirds.com/contact" target="_blank">Contact</a> ·
          <a href="https://themanybirds.com/guidelines-ethics-authorship-and-code-o-conduct" target="_blank">Guidelines</a>
        </p>
      </div>
      <!-- MANYDOGS -->
      <div style="padding:18px; background:#E8F7FC; border:1px solid #F0E7C5; border-radius:10px;">
        <h4 style="margin-top:0; color:#364362;">ManyDogs</h4>
        <p style="margin-bottom:0;">
          <a href="https://manydogs.org/getinvolved.html" target="_blank">Get Involved</a> ·
          <a href="https://manydogs.org/faq.html" target="_blank">FAQ</a> ·
          <a href="https://manydogs.org/codeofconduct.html" target="_blank">Code of Conduct</a>
        </p>
      </div>
      <!-- MANYFISHES -->
      <div style="padding:18px; background:#E8F7FC; border:1px solid #F0E7C5; border-radius:10px;">
        <h4 style="margin-top:0; color:#364362;">ManyFishes</h4>
        <p style="margin-bottom:0;">
          <a href="https://themanyfishes.github.io/ManyFishes1/" target="_blank">Projects</a> ·
          <a href="mailto:themanyfishes@gmail.com">Contact (Email)</a> ·
          <a href="https://docs.google.com/document/d/1VTaTCqcrVQm9igC20co-LILRgSWfoYObTi11qOBqNWY/edit?tab=t.0" target="_blank">Collaboration Agreement</a> ·
          <a href="https://themanyfishes.github.io/COC/" target="_blank">Code of Conduct</a>
        </p>
      </div>
      <!-- THE MANYMANYS -->
      <div style="padding:18px; background:#E8F7FC; border:1px solid #F0E7C5; border-radius:10px;">
        <h4 style="margin-top:0; color:#364362;">The ManyManys</h4>
        <p style="margin-bottom:0;">
          <a href="https://manymanys.github.io/MM1/" target="_blank">Projects</a> ·
          <a href="https://manymanys.github.io/getinvolved/" target="_blank">Get Involved</a> ·
          <a href="https://drive.google.com/file/d/1USNNKrLwFyL_r_Z1HMCga4A4NGMuttdO/view" target="_blank">Collaboration Agreement</a> ·
          <a href="https://manymanys.github.io/COC/" target="_blank">Code of Conduct</a>
        </p>
      </div>
      <!-- MANYPRIMATES -->
      <div style="padding:18px; background:#E8F7FC; border:1px solid #F0E7C5; border-radius:10px;">
        <h4 style="margin-top:0; color:#364362;">ManyPrimates</h4>
        <p style="margin-bottom:0;">
          Contact (Email) ·
          <a href="https://manyprimates.github.io/" target="_blank">Projects</a> ·
          <a href="https://manyprimates.github.io/authorship" target="_blank">Authorship Guidelines</a> ·
          <a href="https://manyprimates.github.io/ethics" target="_blank">Ethics Guidelines</a>
        </p>
      </div>
      <!-- PSYCHOLOGICAL SCIENCE ACCELERATOR -->
      <div style="padding:18px; background:#E8F7FC; border:1px solid #F0E7C5; border-radius:10px;">
        <h4 style="margin-top:0; color:#364362;">Psychological Science Accelerator (PSA)</h4>
        <p style="margin-bottom:0;">
          <a href="https://psysciacc.org/join.html" target="_blank">Join the PSA</a> ·
          <a href="https://psysciacc.org/projects.html" target="_blank">Projects</a> ·
          <a href="https://docs.google.com/document/d/18_od1Ywo3iJsn78HEKbb9SyQYF8-_Lw2FG3aHiiav4E/edit?tab=t.0" target="_blank">Membership Policies</a> ·
          <a href="https://docs.google.com/document/d/1I81lPGTAPoK-ACAthQDBQhVkf3KJqwIamcTyLMM75kk/edit?tab=t.0#heading=h.bcf6vwg2u1v2" target="_blank">Code of Conduct</a>
        </p>
      </div>
      <!-- STRENGTHENING DEMOCRACY CHALLENGE -->
      <div style="padding:18px; background:#E8F7FC; border:1px solid #F0E7C5; border-radius:10px;">
        <h4 style="margin-top:0; color:#364362;">Strengthening Democracy Challenge</h4>
        <p style="margin-bottom:0;">
          <a href="https://www.strengtheningdemocracychallenge.org/challenge-info" target="_blank">Challenge Information</a> ·
          <a href="https://www.strengtheningdemocracychallenge.org/contact" target="_blank">Contact / Subscribe</a>
        </p>
      </div>
    <div style="display:grid; grid-template-columns:repeat(2, minmax(0, 1fr)); gap:15px; width:100%;">
      <!-- MANYBABIES -->
      <div style="padding:18px; background:#E8F7FC; border:1px solid #F0E7C5; border-radius:10px;">
        <h4 style="margin-top:0; color:#364362;">ManyBabies</h4>
        <p style="margin-bottom:0;">
          <a href="https://manybabies.org/get_involved/" target="_blank">Get Involved</a> ·
          <a href="https://manybabies.org/projects/" target="_blank">Projects</a> ·
          <a href="https://manybabies.org/authorship/" target="_blank">Authorship Guidance</a> ·
          <a href="https://manybabies.org/code_of_conduct/" target="_blank">Code of Conduct</a> ·
          <a href="https://docs.google.com/document/d/10OBQvOG5A0h64Sr_JuSLCiF89LhCUP8xmKeUzrpyLHA/edit?tab=t.0" target="_blank">Collaboration Agreement</a>
        </p>
      </div>
      <!-- MANYBIRDS -->
      <div style="padding:18px; background:#E8F7FC; border:1px solid #F0E7C5; border-radius:10px;">
        <h4 style="margin-top:0; color:#364362;">ManyBirds</h4>
        <p style="margin-bottom:0;">
          <a href="https://themanybirds.com/studies" target="_blank">Studies</a> ·
          <a href="https://themanybirds.com/contact" target="_blank">Contact</a> ·
          <a href="https://themanybirds.com/guidelines-ethics-authorship-and-code-o-conduct" target="_blank">Guidelines</a>
        </p>
      </div>
      <!-- MANYDOGS -->
      <div style="padding:18px; background:#E8F7FC; border:1px solid #F0E7C5; border-radius:10px;">
        <h4 style="margin-top:0; color:#364362;">ManyDogs</h4>
        <p style="margin-bottom:0;">
          <a href="https://manydogs.org/getinvolved.html" target="_blank">Get Involved</a> ·
          <a href="https://manydogs.org/faq.html" target="_blank">FAQ</a> ·
          <a href="https://manydogs.org/codeofconduct.html" target="_blank">Code of Conduct</a>
        </p>
      </div>
      <!-- MANYFISHES -->
      <div style="padding:18px; background:#E8F7FC; border:1px solid #F0E7C5; border-radius:10px;">
        <h4 style="margin-top:0; color:#364362;">ManyFishes</h4>
        <p style="margin-bottom:0;">
          <a href="https://themanyfishes.github.io/ManyFishes1/" target="_blank">Projects</a> ·
          <a href="mailto:themanyfishes@gmail.com">Contact (Email)</a> ·
          <a href="https://docs.google.com/document/d/1VTaTCqcrVQm9igC20co-LILRgSWfoYObTi11qOBqNWY/edit?tab=t.0" target="_blank">Collaboration Agreement</a> ·
          <a href="https://themanyfishes.github.io/COC/" target="_blank">Code of Conduct</a>
        </p>
      </div>
      <!-- THE MANYMANYS -->
      <div style="padding:18px; background:#E8F7FC; border:1px solid #F0E7C5; border-radius:10px;">
        <h4 style="margin-top:0; color:#364362;">The ManyManys</h4>
        <p style="margin-bottom:0;">
          <a href="https://manymanys.github.io/MM1/" target="_blank">Projects</a> ·
          <a href="https://manymanys.github.io/getinvolved/" target="_blank">Get Involved</a> ·
          <a href="https://drive.google.com/file/d/1USNNKrLwFyL_r_Z1HMCga4A4NGMuttdO/view" target="_blank">Collaboration Agreement</a> ·
          <a href="https://manymanys.github.io/COC/" target="_blank">Code of Conduct</a>
        </p>
      </div>
      <!-- MANYPRIMATES -->
      <div style="padding:18px; background:#E8F7FC; border:1px solid #F0E7C5; border-radius:10px;">
        <h4 style="margin-top:0; color:#364362;">ManyPrimates</h4>
        <p style="margin-bottom:0;">
          Contact (Email) ·
          <a href="https://manyprimates.github.io/" target="_blank">Projects</a> ·
          <a href="https://manyprimates.github.io/authorship" target="_blank">Authorship Guidelines</a> ·
          <a href="https://manyprimates.github.io/ethics" target="_blank">Ethics Guidelines</a>
        </p>
      </div>
      <!-- PSYCHOLOGICAL SCIENCE ACCELERATOR -->
      <div style="padding:18px; background:#E8F7FC; border:1px solid #F0E7C5; border-radius:10px;">
        <h4 style="margin-top:0; color:#364362;">Psychological Science Accelerator (PSA)</h4>
        <p style="margin-bottom:0;">
          <a href="https://psysciacc.org/join.html" target="_blank">Join the PSA</a> ·
          <a href="https://psysciacc.org/projects.html" target="_blank">Projects</a> ·
          <a href="https://docs.google.com/document/d/18_od1Ywo3iJsn78HEKbb9SyQYF8-_Lw2FG3aHiiav4E/edit?tab=t.0" target="_blank">Membership Policies</a> ·
          <a href="https://docs.google.com/document/d/1I81lPGTAPoK-ACAthQDBQhVkf3KJqwIamcTyLMM75kk/edit?tab=t.0#heading=h.bcf6vwg2u1v2" target="_blank">Code of Conduct</a>
        </p>
      </div>
      <!-- STRENGTHENING DEMOCRACY CHALLENGE -->
      <div style="padding:18px; background:#E8F7FC; border:1px solid #F0E7C5; border-radius:10px;">
        <h4 style="margin-top:0; color:#364362;">Strengthening Democracy Challenge</h4>
        <p style="margin-bottom:0;">
          <a href="https://www.strengtheningdemocracychallenge.org/challenge-info" target="_blank">Challenge Information</a> ·
          <a href="https://www.strengtheningdemocracychallenge.org/contact" target="_blank">Contact / Subscribe</a>
        </p>
      </div>
    </div>
  </div>
  <!-- INTRODUCTION TO INFRASTRUCTURE AND TOOLS FOR BTS -->
  <div id="bts-infrastructure" style="margin-top:30px;">
    <div class="beginner-section-heading">
      <h2>Introduction to Infrastructure and Tools for BTS</h2>
    </div>
    <p style="mergin-left:30px;">
      Big Team Science relies on shared tools to coordinate work among researchers
      and teams throughout the research process, from study planning to
      dissemination. Different types of tools support different parts of this work:
    </p>
    <div style="display:grid; grid-template-columns:repeat(2, minmax(0, 1fr)); gap:15px; width:100%;">
      <!-- COMMUNICATION -->
      <div style="padding:18px; background:#E8F7FC; border:1px solid #F0E7C5; border-radius:10px;">
        <h4 style="margin-top:0; color:#364362;">Communication Platforms</h4>
        <p>
          To exchange updates and discuss questions across sites, teams use
          communication platforms such as
          <a href="https://slack.com/pricing/free" target="_blank">Slack</a>
          or <a href="https://discord.com/" target="_blank">Discord</a>.
        </p>
      </div>
      <!-- PROJECT MANAGEMENT -->
      <div style="padding:18px; background:#E8F7FC; border:1px solid #F0E7C5; border-radius:10px;">
        <h4 style="margin-top:0; color:#364362;">Project Management Tools</h4>
        <p>
          To coordinate responsibilities and track tasks and deadlines, teams
          use project management tools such as
          <a href="https://staplescience.com/" target="_blank">STAPLE</a>
          or <a href="https://github.com/features/issues" target="_blank">GitHub Projects</a>.
        </p>
      </div>
      <!-- PREREGISTRATION -->
      <div style="padding:18px; background:#E8F7FC; border:1px solid #F0E7C5; border-radius:10px;">
        <h4 style="margin-top:0; color:#364362;">Preregistration Platforms</h4>
        <p>
          To record research questions, methods, and analysis plans in advance,
          teams use preregistration platforms such as
          <a href="https://osf.io/registries" target="_blank">OSF Registries</a>
          or <a href="https://aspredicted.org/" target="_blank">AsPredicted</a>.
        </p>
      </div>
      <!-- RESEARCH REPOSITORIES -->
      <div style="padding:18px; background:#E8F7FC; border:1px solid #F0E7C5; border-radius:10px;">
        <h4 style="margin-top:0; color:#364362;">Research Repositories</h4>
        <p>
          To store, organize, and share data, code, materials, and other research
          outputs, teams use repositories such as
          <a href="https://zenodo.org/" target="_blank">Zenodo</a>,
          <a href="https://researchbox.org/" target="_blank">ResearchBox</a>,
          or <a href="https://github.com/" target="_blank">GitHub</a>.
          GitHub also supports version control, allowing collaborators to track
          and review changes to code and other files.
        </p>
      </div>
      <!-- EXPERIMENT AND DATA COLLECTION -->
      <div style="padding:18px; background:#E8F7FC; border:1px solid #F0E7C5; border-radius:10px;">
        <h4 style="margin-top:0; color:#364362;">Experiment and Data Collection Tools</h4>
        <p>
          To build tasks and collect responses consistently across sites, teams
          use tools such as
          <a href="https://www.psychopy.org/" target="_blank">PsychoPy</a>
          or <a href="https://www.jspsych.org/" target="_blank">jsPsych</a>.
          Data validation checks can also help identify missing, inconsistent,
          or incorrectly formatted responses.
        </p>
      </div>
      <!-- STATISTICAL SOFTWARE -->
      <div style="padding:18px; background:#E8F7FC; border:1px solid #F0E7C5; border-radius:10px;">
        <h4 style="margin-top:0; color:#364362;">Statistical Software</h4>
        <p>
          To clean, analyze, and visualize data, teams use statistical software
          such as <a href="https://www.r-project.org/" target="_blank">R</a>,
          often used with <a href="https://posit.co/download/rstudio-desktop/" target="_blank">RStudio</a>,
          or <a href="https://jasp-stats.org/" target="_blank">JASP</a>.
        </p>
      </div>
      <!-- COLLABORATIVE WRITING -->
      <div style="padding:18px; background:#E8F7FC; border:1px solid #F0E7C5; border-radius:10px;">
        <h4 style="margin-top:0; color:#364362;">Collaborative Writing and Reference Tools</h4>
        <p>
          To draft documents together and organize shared references, teams use
          tools such as <a href="https://workspace.google.com/products/docs/" target="_blank">Google Docs</a>
          and <a href="https://www.zotero.org/" target="_blank">Zotero</a>.
        </p>
      </div>
      <!-- REPRODUCIBLE REPORTING -->
      <div style="padding:18px; background:#E8F7FC; border:1px solid #F0E7C5; border-radius:10px;">
        <h4 style="margin-top:0; color:#364362;">Reproducible Reporting Tools</h4>
        <p>
          To connect analysis code, results, and explanations in one document,
          teams use tools such as <a href="https://quarto.org/" target="_blank">Quarto</a>
          or <a href="https://rmarkdown.rstudio.com/" target="_blank">R Markdown</a>.
        </p>
      </div>
      <!-- PREPRINT PLATFORMS -->
      <div style="padding:18px; background:#E8F7FC; border:1px solid #F0E7C5; border-radius:10px;">
        <h4 style="margin-top:0; color:#364362;">Preprint Platforms</h4>
        <p>
          To make manuscripts publicly accessible before journal publication
          and invite feedback, teams use preprint platforms such as
          <a href="https://osf.io/preprints/psyarxiv" target="_blank">PsyArXiv</a>.
        </p>
      </div>
    </div>
    <p style="font-size:0.9em; margin-top:18px;">
      These examples include free tools and tools with free plans. Some services
      charge for additional features, storage, or online experiment hosting.
    </p>
    <p style="font-size:0.9em;">
      The tools available and their features, pricing, and policies may change
      over time, so teams should check current information when choosing tools
      for their projects.
    </p>
  </div>
</div> <!--- closing outer sidebar and content container --->  

<div id="resource-popup" class="resource-popup">
  <button id="close-popup" class="popup-close">&times;</button>

  <h3>Looking for advanced resources?</h3>

  <p>
    If you're looking for an more information about Big Team Science and Open Science,
    visit our Advanced Resources page.
  </p>

  <a href="{{ site.baseurl }}/resources-advanced/" class="popup-button">
    View Advanced Resources
  </a>
</div>

<script src="{{ site.baseurl }}/assets/js/popup.js"></script>

    
All information has been collected from a variety of sources. We take responsibility for any errors in our dissemination of this information.
