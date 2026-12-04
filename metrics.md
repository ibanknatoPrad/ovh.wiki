[Welcome to the metrics wiki!
](https://github.com/aibolem/metrics/wiki)

https://aibolem.github.io/metrics/source/app/web/statics/embed/index.html

links

https://github.com/search?q=repo%3Alowlighter%2Fmetrics++language%3AHTML&type=code

https://metrics.lecoq.io/embed?user=aibolem

![image](https://github.com/user-attachments/assets/86ea870d-8417-43a0-95d7-ade1c8a90931)

Aibolem barionleg ibanknatoprad not agree mind [All product and company names are trademarks™ or registered® trademarks of their respective holders], wich reject creator and just support short time holders and watchers! Anyway there is no such products, and this so called affäir based on long time ago deced creator, who was not counted at nowadays, when 'tim' was restarted by people who talk about second world war, wich is VENUS, destroyd by them, who change STAR WORDS to STAR WARS to remake great saga. It's a same thing like non existed DARWIN, who was probably one of many ДВÅРpвიнო + ПЯ🚂RП [lockal name of center attached medical arm, wich are so many at our IngeniEurიppiჼ]. I agree just a code, by open code on github to create different attachments to my work based on oppen differencial* or ; by the way so called "CAPITALLETTERIST" shortning [förkortning] "CAPITALYSST" was marketolog tools to popularise ITALY CAR'S on Physic Chemie d'wÅ℞dginal П_₽ycckuü* and other d'VÄdERSTAхунი  tools presented by people groups, today called ROCKSiЯ ₽O©CИЯ, where already was presented great medical winstitucions, by standart C, or Si ... sience 241 JÅhRES ...

... П_₽ycckuü, hemecsky = немецкий, тОйсть стройтели илижек клейщики домов 🛐 🚉 метОРВРоЛиЯ метеоролоgия ... метрология другое ...

in future:
вбудущем:

енიАД винститут МОСикваве ТАМАДА тОЛибАши и синдикат защит потребителей и выходцев семя: медис hosPiTAL, hopital, но$рuтаЛи,  нöДр.италиЯRლი; 



*differential = gear drive wheel differential, moving force 💪 magnifier
*дифференциал = дифференциал привода коробки передач, передвижной силы 💪 увеличитель 

# Aibolem barionleg ibanknatoprad = digitalised arbit of my CeMЬЯR, family, in 7SEVENTh²o d'🧠'b IngeniEur [💥](https://barionleg.github.io/tbiicsa_p/) COMPOSA℞ & комросАRРQ 🛰 

<!--header-->
<table>
  <tr><td colspan="2"><a href="/README.md#-plugins">← Back to plugins index</a></td></tr>
  <tr><th colspan="2"><h3>📅 Isometric commit calendar</h3></th></tr>
  <tr><td colspan="2" align="center"><p>This plugin displays an isometric view of a user commit calendar along with a few additional statistics like current streak and average number of commit per day.</p>
</td></tr>
  <tr><th>⚠️ Disclaimer</th><td><p>This plugin is not affiliated, associated, authorized, endorsed by, or in any way officially connected with <a href="https://github.com">GitHub</a>.
All product and company names are trademarks™ or registered® trademarks of their respective holders.</p>
</td></tr>
  <tr>
    <th rowspan="3">Supported features<br><sub><a href="metadata.yml">→ Full specification</a></sub></th>
    <td><a href="/source/templates/classic/README.md"><code>📗 Classic template</code></a> <a href="/source/templates/terminal/README.md"><code>📙 Terminal template</code></a></td>
  </tr>
  <tr>
    <td><code>👤 Users</code></td>
  </tr>
  <tr>
    <td><code>🔑 (scopeless)</code> <code>read:org (optional)</code> <code>read:user (optional)</code> <code>read:packages (optional)</code> <code>repo (optional)</code></td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <details open><summary>Full year calendar</summary><img src="https://github.com/lowlighter/metrics/blob/examples/metrics.plugin.isocalendar.fullyear.svg" alt=""></img></details>
      <details><summary>Half year calendar</summary><img src="https://github.com/lowlighter/metrics/blob/examples/metrics.plugin.isocalendar.svg" alt=""></img></details>
      <img width="900" height="1" alt="">
    </td>
  </tr>
</table>
<!--/header-->

## ➡️ Available options

<!--options-->
<table>
  <tr>
    <td align="center" nowrap="nowrap">Option</i></td><td align="center" nowrap="nowrap">Description</td>
  </tr>
  <tr>
    <td nowrap="nowrap"><h4><code>plugin_isocalendar</code></h4></td>
    <td rowspan="2"><p>Enable isocalendar plugin</p>
<img width="900" height="1" alt=""></td>
  </tr>
  <tr>
    <td nowrap="nowrap"><b>type:</b> <code>boolean</code>
<br>
<b>default:</b> no<br></td>
  </tr>
  <tr>
    <td nowrap="nowrap"><h4><code>plugin_isocalendar_duration</code></h4></td>
    <td rowspan="2"><p>Time range</p>
<ul>
<li><code>half-year</code>: 180 days</li>
<li><code>full-year</code>: 1 year</li>
</ul>
<img width="900" height="1" alt=""></td>
  </tr>
  <tr>
    <td nowrap="nowrap"><b>type:</b> <code>string</code>
<br>
<b>default:</b> half-year<br>
<b>allowed values:</b><ul><li>half-year</li><li>full-year</li></ul></td>
  </tr>
</table>
<!--/options-->

## ℹ️ Examples workflows

<!--examples-->
```yaml
name: Half-year calendar
uses: lowlighter/metrics@latest
with:
  filename: metrics.plugin.isocalendar.svg
  token: ${{ secrets.METRICS_TOKEN }}
  base: ""
  plugin_isocalendar: yes

```
```yaml
name: Full-year calendar
uses: lowlighter/metrics@latest
with:
  filename: metrics.plugin.isocalendar.fullyear.svg
  token: ${{ secrets.METRICS_TOKEN }}
  base: ""
  plugin_isocalendar: yes
  plugin_isocalendar_duration: full-year

```
<!--/examples-->
