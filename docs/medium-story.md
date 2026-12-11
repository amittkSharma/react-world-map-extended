# "Can We Just Put It on a Map?" A React World Map That Does More Than Look Pretty

*How I stopped dreading the most innocent sentence in product meetings*

![A colourful world map with a legend](https://raw.githubusercontent.com/amittkSharma/react-world-map-extended/main/docs/images/hero.png)

Every dashboard meeting has the same turning point. The numbers are on the screen, the charts are fine, everyone is nodding. Then someone leans back, tilts their head a little, and says:

"Could we just put this on a map?"

Note the word *just*. It does a lot of work in that sentence.

A while ago I was on a call with a small travel company. I'll call the founder Lena, because she'd hate to see her real name in a tech blog. Lena had a spreadsheet of bookings by country and a website that looked lovely, and she wanted the two to meet. "Nothing fancy," she said. "A world map. You click France, it tells you about France. And the countries we sell more in should be darker. Oh, and my sales team wants to compare a few countries side by side. Just that."

Just that.

Anyone who has built one of these knows the drawing is the easy part. There are good libraries that will draw a world map in React in five minutes. The trouble starts on day two. Where does the capital of Uruguay come from? What happens when someone wants to compare Brazil, Peru and Chile? Why does every country look the same pale blue because India's number is a hundred times bigger than the rest? And what happens when the marketing intern types "Germany" in the country column instead of "DE"?

I built `@amittksharma/react-world-map-extended` for that second day. It takes a solid map drawing library, [`react-svg-worldmap`](https://github.com/ianwilliams/react-svg-worldmap), and adds what you would otherwise write yourself: country details, selecting several countries, comparing them, and colouring the map with your own data.

Here is what it does, told through a few situations you might recognise.

---

## The five-minute version

```sh
npm install @amittksharma/react-world-map-extended
```

It works with React 18 and 19, and TypeScript types are included.

```tsx
import { ExtendedWorldMap } from '@amittksharma/react-world-map-extended'

export const App = () => <ExtendedWorldMap showDetails />
```

That is the whole thing. You get a world map, two small groups of radio buttons ("Map colours" and "Information on click"), and a details card that fills in when someone clicks a country: capital, region, languages, currency, calling code, and a link to the country's Wikipedia page.

![The details card for France](https://raw.githubusercontent.com/amittkSharma/react-world-map-extended/main/docs/images/details.png)

The country facts ship with the package. You don't need an API key or a second service, and there is no "we'll fill this in later" placeholder data.

If you want to know about the click in your own code, say to send an analytics event or move the page somewhere else, there's a callback for that:

```tsx
<ExtendedWorldMap
  showDetails
  onCountryClick={(info, context) => console.log(context.countryName, info)}
/>
```

---

## Use case 1: The geography homework helper

My neighbour's son had a school project on South America. He didn't need charts. He needed to click a country and find out what language people speak there and what money they use.

That is exactly the default experience. Switch "Information on click" to the complete view and the card groups everything into **Geography**, **Currency**, **Language** and **Calling codes**. Flip "Map colours" to colourful and every country gets its own colour. Pick a palette if you prefer continents or regions:

```tsx
<ExtendedWorldMap showDetails defaultColorMode="Colorful" palette="continent" />
```

A small legend explains the colours. For a learning site, a travel blog or an "about our offices" page, you could stop here.

The map also works from the keyboard, which a lot of map components forget. Tab moves to a country, Enter selects it, and Escape clears the selection. A child on a school laptop with a broken trackpad, or anyone who simply doesn't use a mouse, can use it.

---

## Use case 2: "Should we open in Portugal or Spain?"

Back to Lena's sales team. Their question was never "tell me about one country". It was "show me these three next to each other".

A normal click selects one country. **Shift+click** (or Cmd/Ctrl+click) adds more. The card becomes a list, one entry per country, and the selected countries get a red outline while the rest of the map fades so the selection stands out.

![Three selected countries in a list](https://raw.githubusercontent.com/amittkSharma/react-world-map-extended/main/docs/images/multi.png)

By default you can select up to five countries. That limit is a choice, not a rule:

```tsx
<ExtendedWorldMap showDetails maxSelected={Infinity} tableFrom={4} />
```

Once the selection reaches `tableFrom` countries (six by default), the list turns into a **sortable table**: one row per country and one column per fact. Click a column header to sort. In number columns the highest and lowest values are marked, which saves a surprising amount of squinting. Point at a country on the map and its row lights up.

Phones and tablets have no Shift key, so on touch screens a small **Select multiple** switch appears on the map. You don't need to build a mobile version separately.

If your app needs to own the selection, for example to keep it in the URL so a colleague can open the same comparison, you can control it like any other React input:

```tsx
const [countries, setCountries] = useState(['PT', 'ES'])

<ExtendedWorldMap
  showDetails
  selectedCountries={countries}
  onSelectionChange={setCountries}
/>
```

Unknown codes and duplicates are ignored quietly, so a hand-edited URL won't break anything.

---

## Use case 3: Your numbers, on the map

This is the part Lena cared about most: "the countries we sell more in should be darker."

You give the map a small object, or a JSON file, with two parts. One part lists the **properties** you want to show, each with a colour. The other part has one row of numbers per **country**:

```tsx
const data = {
  properties: [
    { name: 'Bookings', color: '#1a73e8' },
    { name: 'Average stay (nights)', color: '#d55e00' },
  ],
  countries: [
    { country: 'FR', Bookings: 1240, 'Average stay (nights)': 6.5 },
    { country: 'PRT', Bookings: 860, 'Average stay (nights)': 8.1 },
    { country: 'JP', Bookings: 410, 'Average stay (nights)': null },
  ],
}

<ExtendedWorldMap showDetails countryData={data} />
```

And since a JSON file works as it is, `import data from './bookings.json'` is enough.

![The map coloured by your own data, with a legend and the card](https://raw.githubusercontent.com/amittkSharma/react-world-map-extended/main/docs/images/custom-data.png)

Here is what happens:

- Each country is shaded by its value. The highest gets the property's full colour, the lowest a light tint, and the rest fall in between.
- Countries without a value turn **grey**, so "no data" never looks like "zero".
- A legend shows the property name and the range.
- With two or more properties, a **"Show on map"** dropdown appears, and switching it updates the map, the legend and the card together.
- The card shows your properties **with the labels you wrote**, so the sales team sees "Bookings", not `bookings_count_v2`.

Two-letter and three-letter country codes both work, in any case. Country *names* don't, and that's on purpose: "Deutschland", "Germany" and "Allemagne" are all the same place, and a map that guessed would sometimes guess wrong.

---

## Use case 4: When one country flattens everything

Then the second request arrived: "Can we show population too?"

Population is a sneaky one. India and China are so far ahead of everyone else that a simple scale paints them dark and leaves the rest of the world the same washed-out shade. Technically the map is correct and in practice it tells you nothing.

![Population on a linear scale: India stands out, everyone else is pale](https://raw.githubusercontent.com/amittkSharma/react-world-map-extended/main/docs/images/scale-linear.png)

You fix it per property, right in the data:

```json
{ "name": "Population (millions)", "color": "#d55e00", "scale": "quantile", "classes": 5 }
{ "name": "GDP (bn)", "color": "#1a73e8", "scale": "log" }
{ "name": "Literacy rate (%)", "color": "#009e73", "min": 50, "max": 100 }
```

- **Quantile** sorts the countries into groups of equal size and gives each group its own shade. The legend lists the groups and their ranges.
- **Log** suits values that span several orders of magnitude, such as GDP.
- **min/max** clips the extremes so the middle of the range gets the contrast.

![The same population on a quantile scale: every class has its own shade](https://raw.githubusercontent.com/amittkSharma/react-world-map-extended/main/docs/images/scale-quantile.png)

The same map is suddenly readable. One file can mix all three, since every property has its own scale.

---

## Use case 5: The intern and the spreadsheet

Data always has mistakes in it. Sooner or later, someone types `"twelve"` where a number should be, adds Spain twice, or leaves a column empty.

Many components either crash or show a blank map and leave you guessing. This one keeps going. It leaves out the broken parts, draws everything it can, and tells you what was wrong: which row, which property and what the problem was.

```tsx
<ExtendedWorldMap
  showDetails
  countryData={data}
  onDataIssues={(issues) => console.table(issues)}
/>
```

![Mistakes in the data, reported to your code](https://raw.githubusercontent.com/amittkSharma/react-world-map-extended/main/docs/images/invalid-data.png)

If you leave out `onDataIssues`, the problems show up as a console warning. If nothing usable is left, the normal map is shown instead of an empty box.

For teams that update the data file often, there are two more safety nets. `validateCountryData(data)` checks a file without drawing anything, so it fits nicely into a unit test that fails before bad data gets merged. And the package ships a JSON schema (`@amittksharma/react-world-map-extended/country-data.schema.json`), so your editor underlines mistakes as you type.

---

## Use case 6: Making it fit your page

A map that looks like it came from a different website is worse than no map. Three things help here.

**Where the card goes.** The details card can sit below, above, left, right, or on top of the map as an overlay:

```tsx
<ExtendedWorldMap
  showDetails
  detailsOptions={{ position: 'right', headingLevel: 2, fontFamily: 'Georgia, serif' }}
/>
```

![The details card beside the map](https://raw.githubusercontent.com/amittkSharma/react-world-map-extended/main/docs/images/position-right.png)

On narrow screens a side card moves above or below the map so it isn't squeezed. The `headingLevel` option looks like a small thing, but it keeps your page outline correct for screen readers.

**Where the controls go.** Some designers want the radio buttons in a sidebar, not on the map. They are a separate component, and a small hook keeps both pieces in sync:

```tsx
import {
  ExtendedWorldMap,
  WorldMapControls,
  useWorldMapModes,
} from '@amittksharma/react-world-map-extended'

const modes = useWorldMapModes({ defaultColorMode: 'Colorful' })

<aside><WorldMapControls {...modes} orientation="vertical" /></aside>
<ExtendedWorldMap showControls={false} {...modes} />
```

**Your brand colours.** Borders, outlines, the legend box and the card are all CSS variables:

```tsx
<ExtendedWorldMap style={{ '--rwme-stroke': '#336' } as React.CSSProperties} />
```

You don't need to fork anything or fight `!important`.

---

## What it doesn't do (yet)

Here is what it can't do yet, so you don't find out the hard way:

- Your own data is **numbers only**. Text categories ("Open", "Coming soon") and data that goes both ways, like profit and loss, can't be coloured yet.
- The labels and messages are **English only** for now.
- Antarctica isn't drawn, and Northern Cyprus and Somaliland have no country code, so they can't hold data.
- It's tested with automated tests and in Chrome. Real-device and screen-reader testing is still on my list.

The full list lives in the README, and pull requests are very welcome.

---

## So, can we just put it on a map?

These days, when someone in a meeting says it, I don't sigh any more. I say yes and install one package. Then I spend the time I saved on the part that matters: what the numbers actually mean.

Lena's map went live with bookings, average stay, and a population layer on a quantile scale that her sales team now argues over every Monday. That seems like the right use for a map.

If you have a "just put it on a map" moment coming up, give it a try:

```sh
npm install @amittksharma/react-world-map-extended
```

- **npm:** [@amittksharma/react-world-map-extended](https://www.npmjs.com/package/@amittksharma/react-world-map-extended)
- **GitHub:** [amittkSharma/react-world-map-extended](https://github.com/amittkSharma/react-world-map-extended)

If it helps you, a star on GitHub keeps me motivated. If it doesn't, open an issue and tell me why. I'd honestly like to know.
