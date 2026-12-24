# EDGE SEO + AI Visibility widgets

One live, combined widget per active SEO client:

- **Keyword rankings**: the client's published keyword report from the SEO tool (`publicViews/kwreport-<id>`), shown exactly as its shared link shows it.
- **AI Visibility**: the same widgets, in the same order, as the client's published AI Visibility report (`publicViews/aireport-<id>`), for **December 2026**, with live numbers from the EDGE AI Visibility tracker.

Everything is read live when a widget opens. Publishing or syncing in the SEO tool updates every widget; nothing here needs a redeploy.

## Links

- All clients: https://edgemarketingca.github.io/seo-ai-widgets/
- One client: `https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=<client>`
- The widget itself: `https://edgemarketingca.github.io/seo-ai-widgets/widget.html?c=<client id>` (add `&m=YYYY-MM` for another AI Visibility month)

## Embedding

```html
<iframe src="https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=<client>" style="width:100%;height:2600px;border:0" title="SEO and AI Visibility"></iframe>
```

The widget posts its height to the page around it (`{t: 'edge-widget-h', h}`), so a page that listens can size the frame exactly. Where the frame height is fixed (AgencyAnalytics), set it to fit the client's report.

## Files

| File | What it is |
|---|---|
| `widget.html` | The combined widget. |
| `ai-report-month.js` | A copy of the SEO tool's `ai-report2.js` with one addition: `opts.month` picks the report month. |
| `config.js` | The SEO tool's address, its public Firebase web config, and the default month (`2026-12`). |
| `clients.json` | Every active client with a published AI Visibility report (60), and their keyword report where they have one. |

## Clients

| Client | Keywords | AI Visibility | Widget |
|---|---|---|---|
| Advance Construction | ✓ | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=advance-construction](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=advance-construction) |
| Advocate Law | ✓ | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=advocate-law](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=advocate-law) |
| Andrew Russell | ✓ | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=andrew-russell](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=andrew-russell) |
| Appliance Service Centre | ✓ | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=appliance-service-centre](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=appliance-service-centre) |
| Ascension Blinds | — | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=ascension-blinds](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=ascension-blinds) |
| Bardown Excavating | ✓ | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=bardown-excavating](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=bardown-excavating) |
| Black Rock Garage | ✓ | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=black-rock-garage](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=black-rock-garage) |
| C.J. Plumbing & Heating | — | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=c-j-plumbing-and-heating](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=c-j-plumbing-and-heating) |
| CARE Industries | — | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=care-industries](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=care-industries) |
| CBA | ✓ | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=cba](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=cba) |
| CBO | ✓ | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=cbo](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=cbo) |
| Charis Village | — | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=charis-village](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=charis-village) |
| City Centre Vacuum | — | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=city-centre-vacuum](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=city-centre-vacuum) |
| Clearline Projects | ✓ | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=clearline-projects](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=clearline-projects) |
| Diamond Valley | ✓ | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=diamond-valley](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=diamond-valley) |
| Drive Defence | ✓ | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=drive-defence](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=drive-defence) |
| Easyleads | — | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=easyleads](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=easyleads) |
| EDGE Marketing | ✓ | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=edge-marketing](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=edge-marketing) |
| Electrogas | ✓ | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=electrogas](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=electrogas) |
| FAA Feeder Association | — | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=faa-feeder-association](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=faa-feeder-association) |
| First Steps Elementary Academy | ✓ | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=first-steps-elementary-academy](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=first-steps-elementary-academy) |
| G. Douglas Vallee (LC) | ✓ | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=g-douglas-vallee-lc](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=g-douglas-vallee-lc) |
| GEM Silage | ✓ | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=gem-silage](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=gem-silage) |
| Genovese Trauma & PTSD Recovery | ✓ | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=genovese-trauma-and-ptsd-recovery](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=genovese-trauma-and-ptsd-recovery) |
| Goldridge Industries | ✓ | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=goldridge-industries](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=goldridge-industries) |
| Grubb Engineering | ✓ | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=grubb-engineering](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=grubb-engineering) |
| Gull Lake Centre | — | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=gull-lake-centre](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=gull-lake-centre) |
| HR Pacific | ✓ | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=hr-pacific](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=hr-pacific) |
| Integral | — | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=integral](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=integral) |
| Jbs Custom Curbing | — | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=jbs-custom-curbing](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=jbs-custom-curbing) |
| Jigsaw Learning | ✓ | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=jigsaw-learning](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=jigsaw-learning) |
| Kasota East Camp | — | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=kasota-east-camp](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=kasota-east-camp) |
| KCB Design & Build | ✓ | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=kcb-design-and-build](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=kcb-design-and-build) |
| Legacy Accounting | ✓ | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=legacy-accounting](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=legacy-accounting) |
| Lesher Real Estate | ✓ | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=lesher-real-estate](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=lesher-real-estate) |
| Mach Energy | ✓ | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=mach-energy](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=mach-energy) |
| McKenzie's Trails West | ✓ | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=mckenzie-s-trails-west](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=mckenzie-s-trails-west) |
| Montare | ✓ | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=montare](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=montare) |
| Mountain View Precast | ✓ | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=mountain-view-precast](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=mountain-view-precast) |
| Noah Homes | ✓ | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=noah-homes](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=noah-homes) |
| Novamen | ✓ | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=novamen](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=novamen) |
| Orich | ✓ | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=orich](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=orich) |
| PayScore | — | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=payscore](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=payscore) |
| Pelican View Estates | ✓ | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=pelican-view-estates](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=pelican-view-estates) |
| Phoenix Construction | ✓ | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=phoenix-construction](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=phoenix-construction) |
| Phypers Defence | ✓ | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=phypers-defence](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=phypers-defence) |
| Phypers Family | ✓ | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=phypers-family](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=phypers-family) |
| Pitman Concrete | ✓ | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=pitman-concrete](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=pitman-concrete) |
| Pro-Water Conditioning | — | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=pro-water-conditioning](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=pro-water-conditioning) |
| Protec Pest Control | — | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=protec-pest-control](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=protec-pest-control) |
| Rural Crime Watch | ✓ | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=rural-crime-watch](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=rural-crime-watch) |
| Solid ICF | — | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=solid-icf](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=solid-icf) |
| Strategis | — | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=strategis](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=strategis) |
| Sundance Property Management | — | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=sundance-property-management](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=sundance-property-management) |
| Terra-Sano | ✓ | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=terra-sano](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=terra-sano) |
| Vanderwal Ag | ✓ | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=vanderwal-ag](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=vanderwal-ag) |
| Vibe Drive Technologies | ✓ | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=vibe-drive-technologies](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=vibe-drive-technologies) |
| Wayco Environmental | ✓ | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=wayco-environmental](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=wayco-environmental) |
| Westwood Estates | ✓ | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=westwood-estates](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=westwood-estates) |
| Window Masters | ✓ | ✓ | [https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=window-masters](https://edgemarketingca.github.io/seo-ai-widgets/widget.html?client=window-masters) |
