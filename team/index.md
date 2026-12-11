---
title: Team
nav:
  order: 3
  tooltip: Meet the Team
---

<style>
.team-container {
    display: flex;
    align-items: center;
    gap: 20px;
    margin-bottom: 20px;
}
.team-photo {
    width: 180px; /* Adjust size as needed */
    border-radius: 10px;
}
.team-info {
    flex: 1;
}
</style>

# Meet Our Team

We’re a thriving research group and always keen to hear from self-motivated and curious scientists, visiting students, and visiting scholars interested in joining the lab!

## Principal Investigator


<div class="team-container">
    <img src="/images/zutao.jpg" alt="Zutao's Photo" class="team-photo">
    <div class="team-info">
        <h3>Dr. Zutao Yu</h3>
              <p>2025.05 - Present |   Principal Investigator, Genome Institute of Singapore</p>
              <p>2020.09 - 2025.04 |   (Senior) Research Associate, University of Cambridge</p>
              <p>2018.10 - 2020.08 |   Research Associate, Kyoto University</p>
              <p>2015.10 - 2018.09 |   Ph.D. in Chemical Biology, Kyoto University</p>
              <p>2012.09 - 2015.06 |   M. Med. in Medicinal Chemistry, Central South University</p>
    </div>
</div>


Dr. Zutao Yu is interested in nucleic acid chemical biology. His work bridges chemical biology and genomic medicine. He is interested in elucidating the roles of the epigenome and (epi-) transcriptome in both physiological and pathological conditions and developing strategies to manipulate them by targeting DNA and RNA. He uses advanced chemical biology techniques, such as drug-chromatin interaction detection, bifunctional molecules, in situ on-target drug screening, and next-generation sequencing. His future research aims to innovate transcriptome- and genome-targeting strategies to modulate functional genomics in disease contexts like cancer, infectious diseases, and neurodegenerative disorders.


## Lab members

{% include list.html data="members" component="portrait" filter='status != "past"' %}

## Past members

{% assign past_members = site.members | data_filter: 'status == "past" and visible != false' %}

<ul>
{% for member in past_members %}
  <li>
    <strong>{{ member.name }}</strong>{% if member.title %}, {{ member.title }}{% endif %}{% if member.period %}, {{ member.period }}{% endif %}
  </li>
{% endfor %}
</ul>

## Lab photos

Click here to see our lab moments. Internal resources including protocols, meeting notes, and lab documents are available to lab members only.

{% include button.html text="Access Lab Drive" link="https://drive.google.com/drive/folders/1_pdI3qvJMiozR4_rBEYLgqmKZJK3PZPM?usp=drive_link](https://drive.google.com/drive/folders/1iBOqi-Xyz-43PhwG-uxrdf2Fi16ktgrq?usp=sharing" icon="fa-brands fa-google-drive" %}

---
