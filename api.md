# API index

> Source: https://elicitjs.github.io/api/ · Elicit.js 0.9.0-alpha.0

Every keyword Elicit.js exports, by namespace, with its own options and the page that documents it. Universal options (`channels`, `edits`, …) are listed once per namespace.

## plot

Marks draw the rows of your dataset.

Universal options: `channels`, `id`, `edits`, `table`, `tip`, `clip`, `motion`, `contains`, `where`.

- `plot.arc(options)`: `outerRadius`, `innerRadius`, `padAngle`, `arc`, `start`, `end`, `handles`, `handleSize`, `handleColor` ([docs](https://elicitjs.github.io/marks/arc.md))
- `plot.area(options)`: `orientation`, `curve`, `handles`, `handleSize`, `handleColor`, `connect`, `gradient` ([docs](https://elicitjs.github.io/marks/area.md))
- `plot.areaX(options)` ([docs](https://elicitjs.github.io/marks/area.md))
- `plot.areaY(options)` ([docs](https://elicitjs.github.io/marks/area.md))
- `plot.bar(options)`: `orientation`, `handles`, `handleSize`, `handleColor`, `gradient`, `cornerRadius` ([docs](https://elicitjs.github.io/marks/bar.md))
- `plot.barX(options)` ([docs](https://elicitjs.github.io/marks/bar.md))
- `plot.barY(options)` ([docs](https://elicitjs.github.io/marks/bar.md))
- `plot.composite(options)`: `parts`, `discreteScale` ([docs](https://elicitjs.github.io/marks/composite.md))
- `plot.curve(options)`: `orientation`, `length` ([docs](https://elicitjs.github.io/marks/curve.md))
- `plot.curveX(options)` ([docs](https://elicitjs.github.io/marks/curve.md))
- `plot.curveY(options)` ([docs](https://elicitjs.github.io/marks/curve.md))
- `plot.donut(options)` ([docs](https://elicitjs.github.io/marks/arc.md))
- `plot.dotStack(options)`: `orientation`, `gap`, `ghost`, `label` ([docs](https://elicitjs.github.io/marks/dotstack.md))
- `plot.dotStackX(options)` ([docs](https://elicitjs.github.io/marks/dotstack.md))
- `plot.dotStackY(options)` ([docs](https://elicitjs.github.io/marks/dotstack.md))
- `plot.ellipse(options)` ([docs](https://elicitjs.github.io/marks/ellipse.md))
- `plot.face(options)`: `ink` ([docs](https://elicitjs.github.io/marks/face.md))
- `plot.geoBasemap(options)`: `geojson`, `stroke`, `strokeWidth`, `fill` ([docs](https://elicitjs.github.io/marks/geo.md))
- `plot.geoLine(options)`: `handles`, `handleSize`, `handleColor`, `closed` ([docs](https://elicitjs.github.io/marks/geo/shapes.md))
- `plot.geoPoint(options)` ([docs](https://elicitjs.github.io/marks/geo/points.md))
- `plot.geoPolygon(options)`: `handles`, `handleSize`, `handleColor` ([docs](https://elicitjs.github.io/marks/geo/shapes.md))
- `plot.geoRect(options)` ([docs](https://elicitjs.github.io/marks/geo/shapes.md))
- `plot.geoText(options)`: `format` ([docs](https://elicitjs.github.io/marks/geo/points.md))
- `plot.geoTile(options)`: `url`, `subdomains`, `tileSize`, `minZoom`, `maxZoom`, `zoomOffset`, `attribution`, `attributionSize`, `opacity` ([docs](https://elicitjs.github.io/marks/geo.md))
- `plot.image(options)` ([docs](https://elicitjs.github.io/marks/image.md))
- `plot.line(options)`: `orientation`, `curve`, `handles`, `handleSize`, `handleColor`, `connect`, `closed` ([docs](https://elicitjs.github.io/marks/line.md))
- `plot.lineX(options)` ([docs](https://elicitjs.github.io/marks/line.md))
- `plot.lineY(options)` ([docs](https://elicitjs.github.io/marks/line.md))
- `plot.link(options)`: `curve`, `curvature`, `spread`, `arrow`, `sourceArrow`, `targetArrow`, `arrowSize`, `inset`, `sourceInset`, `targetInset`, `loopRadius`, `format`, `labelBackground`, `labelPadding`, `labelRadius`, `labelOpacity`, `cornerRadius`, `sourceSide`, `targetSide`, `sourceOffset`, `targetOffset`, `dock`, `gap`, `handles`, `handleSize`, `handleColor` ([docs](https://elicitjs.github.io/marks/network/links.md))
- `plot.needle(options)`: `length`, `handleSize`, `baseWidth`, `tipWidth` ([docs](https://elicitjs.github.io/marks/needle.md))
- `plot.node(options)`: `shape`, `format` ([docs](https://elicitjs.github.io/marks/network/drawing.md))
- `plot.path(options)` ([docs](https://elicitjs.github.io/marks/line.md))
- `plot.point(options)`: `shape` ([docs](https://elicitjs.github.io/marks/point.md))
- `plot.polygon(options)` ([docs](https://elicitjs.github.io/marks/line.md))
- `plot.rect(options)`: `orientation`, `width`, `height`, `cornerRadius`, `gradient` ([docs](https://elicitjs.github.io/marks/rect.md))
- `plot.rectX(options)` ([docs](https://elicitjs.github.io/marks/rect.md))
- `plot.rectY(options)` ([docs](https://elicitjs.github.io/marks/rect.md))
- `plot.rule(options)`: `orientation`, `discreteScale` ([docs](https://elicitjs.github.io/marks/axes.md))
- `plot.ruleX(options)` ([docs](https://elicitjs.github.io/marks/axes.md))
- `plot.ruleY(options)` ([docs](https://elicitjs.github.io/marks/axes.md))
- `plot.shape(options)` ([docs](https://elicitjs.github.io/marks/shape.md))
- `plot.sticker(options)`: `padding`, `cornerRadius`, `maxWidth`, `minWidth`, `minHeight`, `lineHeight`, `format` ([docs](https://elicitjs.github.io/marks/sticker.md))
- `plot.text(options)`: `orientation`, `format`, `wrap`, `lineHeight`, `avoidOverlap` ([docs](https://elicitjs.github.io/marks/text.md))
- `plot.textX(options)` ([docs](https://elicitjs.github.io/marks/text.md))
- `plot.textY(options)` ([docs](https://elicitjs.github.io/marks/text.md))
- `plot.tick(options)`: `orientation`, `inset`, `length` ([docs](https://elicitjs.github.io/marks/tick.md))
- `plot.tickX(options)` ([docs](https://elicitjs.github.io/marks/tick.md))
- `plot.tickY(options)` ([docs](https://elicitjs.github.io/marks/tick.md))
- `plot.track(options)`: `path`, `join` ([docs](https://elicitjs.github.io/marks/track.md))
- `plot.trend(options)`: `anchor`, `probe`, `grip`, `handles`, `handleSize`, `handleColor` ([docs](https://elicitjs.github.io/marks/trend.md))
- `plot.trendBand(options)`: `render`, `levels`, `samples`, `seed`, `sigma`, `distribution`, `anchor`, `probe`, `grip`, `handles`, `handleSize`, `handleColor` ([docs](https://elicitjs.github.io/marks/trend.md))
- `plot.waffle(options)`: `orientation`, `unit`, `multiple`, `gap`, `shape`, `showEmpty`, `emptyFill` ([docs](https://elicitjs.github.io/marks/waffle.md))
- `plot.waffleX(options)` ([docs](https://elicitjs.github.io/marks/waffle.md))
- `plot.waffleY(options)` ([docs](https://elicitjs.github.io/marks/waffle.md))

## elements

Chart elements draw a scale: axes, grids and legends.

Universal options: `id`, `edit`, `edits`, `field`, `table`.

- `elements.axis(options)`: `channel`, `anchor`, `transform`, `ticks`, `tickValues`, `tickFormat`, `tickSize`, `tickPadding`, `title`, `titleAngle`, `stroke`, `strokeWidth`, `line`, `fill`, `fontSize`, `fontFamily`, `fontWeight`, `labelAngle`, `titleFill`, `titleFontSize`, `titleFontWeight`, `titlePadding`, `titleAnchor`, `labelAlign`, `labelOffset`, `offset`, `grid`, `handleColor`, `handleSize` ([docs](https://elicitjs.github.io/marks/axes.md))
- `elements.axisRadial(options)`: `channel`, `channels`, `outerRadius`, `innerRadius`, `bandWidth`, `ticks`, `tickValues`, `tickFormat`, `tickSize`, `tickPadding`, `bands`, `title`, `fill`, `stroke`, `strokeWidth`, `fontSize` ([docs](https://elicitjs.github.io/marks/axis-radial.md))
- `elements.axisX(options)` ([docs](https://elicitjs.github.io/marks/axes.md))
- `elements.axisY(options)` ([docs](https://elicitjs.github.io/marks/axes.md))
- `elements.grid(options)`: `channel`, `ticks`, `tickValues`, `stroke`, `strokeWidth`, `strokeDash`, `opacity`, `zero`, `bandPosition` ([docs](https://elicitjs.github.io/marks/axes.md))
- `elements.gridX(options)` ([docs](https://elicitjs.github.io/marks/axes.md))
- `elements.gridY(options)` ([docs](https://elicitjs.github.io/marks/axes.md))
- `elements.legend(options)`: `channel`, `anchor`, `orientation`, `swatchSize`, `gap`, `labelWidth`, `rampLength`, `rampThickness`, `ticks`, `tickValues`, `tickFormat`, `title`, `row`, `stroke`, `fill`, `fontSize`, `handleColor`, `handleSize` ([docs](https://elicitjs.github.io/marks/legend.md))
- `elements.legendColor(options)` ([docs](https://elicitjs.github.io/marks/legend.md))
- `elements.legendSize(options)` ([docs](https://elicitjs.github.io/marks/legend.md))
- `elements.legendSymbol(options)` ([docs](https://elicitjs.github.io/marks/legend.md))

## edit

Edits map a gesture back through a scale to write a column.

Universal options: `type`, `name`, `gesture`, `channel`, `channels`, `when`, `pick`, `threshold`, `scope`, `constrain`, `guide`, `stage`, `advance`, `target`, `cardinality`, `inverts`, `viewport`, `magnifies`, `slot`, `table`, `apply`, `targets`, `cursor`, `grabs`.

- `edit.axis.scale(options)`: `field`, `mode` ([docs](https://elicitjs.github.io/editing/axis.md))
- `edit.brushRect(options)`: `edgeInset`, `resize`, `move` ([docs](https://elicitjs.github.io/editing/handles.md))
- `edit.brushSelect(options)`: `shape`, `multi`, `exclusive`, `clear`, `live` ([docs](https://elicitjs.github.io/editing.md))
- `edit.brushSpan(options)`: `edgeInset`, `spans` ([docs](https://elicitjs.github.io/editing/handles.md))
- `edit.create(options)`: `defaults` ([docs](https://elicitjs.github.io/editing/existence.md))
- `edit.custom(options)`: `defaults`, `into`, `inline`, `multiline`, `spans` ([docs](https://elicitjs.github.io/editing/gestures.md))
- `edit.cycle(options)` ([docs](https://elicitjs.github.io/editing/gestures.md))
- `edit.duplicate(options)`: `defaults`, `mode` ([docs](https://elicitjs.github.io/editing/existence.md))
- `edit.editText(options)`: `inline`, `multiline`, `overflow` ([docs](https://elicitjs.github.io/marks/sticker.md))
- `edit.geo.brush(options)`: `resize`, `move`, `edgeInset` ([docs](https://elicitjs.github.io/marks/geo/shapes.md))
- `edit.geo.create(options)`: `defaults` ([docs](https://elicitjs.github.io/marks/geo/points.md))
- `edit.geo.createRect(options)`: `defaults`, `width`, `height`, `edgeInset` ([docs](https://elicitjs.github.io/marks/geo/shapes.md))
- `edit.geo.draw(options)`: `minDist`, `into`, `defaults` ([docs](https://elicitjs.github.io/marks/geo/shapes.md))
- `edit.geo.move(options)`: `mode` ([docs](https://elicitjs.github.io/marks/geo/points.md))
- `edit.geo.moveSeries(options)` ([docs](https://elicitjs.github.io/marks/geo/shapes.md))
- `edit.hierarchy.fold(options)` ([docs](https://elicitjs.github.io/marks/hierarchy/fold.md))
- `edit.hierarchy.nest(options)`: `defaults` ([docs](https://elicitjs.github.io/marks/hierarchy/editing.md))
- `edit.legend.category(options)` ([docs](https://elicitjs.github.io/editing/legend.md))
- `edit.legend.value(options)` ([docs](https://elicitjs.github.io/editing/legend.md))
- `edit.line.anchor(options)`: `into`, `series` ([docs](https://elicitjs.github.io/editing/sweep.md))
- `edit.line.draw(options)`: `along`, `value`, `samples`, `minDist`, `series`, `into`, `defaults` ([docs](https://elicitjs.github.io/editing/sweep.md))
- `edit.line.moveSeries(options)` ([docs](https://elicitjs.github.io/editing/sweep.md))
- `edit.line.newSeries(options)`: `along`, `value`, `samples`, `series` ([docs](https://elicitjs.github.io/editing/sweep.md))
- `edit.line.removeSeries(options)`: `series` ([docs](https://elicitjs.github.io/editing/sweep.md))
- `edit.line.sweep(options)`: `mode` ([docs](https://elicitjs.github.io/editing/sweep.md))
- `edit.move(options)`: `mode` ([docs](https://elicitjs.github.io/editing/gestures.md))
- `edit.moveSpan(options)` ([docs](https://elicitjs.github.io/editing/handles.md))
- `edit.network.connect(options)`: `defaults` ([docs](https://elicitjs.github.io/marks/network/editing.md))
- `edit.network.reverse(options)` ([docs](https://elicitjs.github.io/marks/network/editing.md))
- `edit.network.rewire(options)` ([docs](https://elicitjs.github.io/marks/network/editing.md))
- `edit.rank(options)` ([docs](https://elicitjs.github.io/editing/gestures.md))
- `edit.remove(options)`: `children` ([docs](https://elicitjs.github.io/editing/existence.md))
- `edit.resize(options)` ([docs](https://elicitjs.github.io/editing/gestures.md))
- `edit.rotate(options)`: `relativeTo`, `pivot`, `fold` ([docs](https://elicitjs.github.io/editing/gestures.md))
- `edit.scale.categories(options)`: `field`, `mode` ([docs](https://elicitjs.github.io/editing/axis.md))
- `edit.select(options)`: `exclusive`, `toggle`, `multi` ([docs](https://elicitjs.github.io/editing/external-controls.md))
- `edit.set(options)` ([docs](https://elicitjs.github.io/editing/external-controls.md))
- `edit.sets.assign(options)`: `defaults` ([docs](https://elicitjs.github.io/marks/sets/editing.md))
- `edit.sets.difference(options)`: `defaults` ([docs](https://elicitjs.github.io/editing.md))
- `edit.sets.group(options)`: `defaults` ([docs](https://elicitjs.github.io/editing.md))
- `edit.sets.intersect(options)`: `defaults` ([docs](https://elicitjs.github.io/editing.md))
- `edit.sets.join(options)`: `defaults` ([docs](https://elicitjs.github.io/editing.md))
- `edit.sets.leave(options)` ([docs](https://elicitjs.github.io/editing.md))
- `edit.sets.toggle(options)`: `defaults` ([docs](https://elicitjs.github.io/marks/sets/editing.md))
- `edit.sets.union(options)` ([docs](https://elicitjs.github.io/editing.md))
- `edit.slide(options)`: `axis`, `increase`, `extent`, `mode` ([docs](https://elicitjs.github.io/editing/gestures.md))
- `edit.stack.cut(options)`: `defaults`, `label` ([docs](https://elicitjs.github.io/editing/sweep.md))
- `edit.stack.edge(options)` ([docs](https://elicitjs.github.io/editing/handles.md))
- `edit.stack.merge(options)` ([docs](https://elicitjs.github.io/editing/sweep.md))
- `edit.toggle(options)`: `defaults` ([docs](https://elicitjs.github.io/editing/gestures.md))
- `edit.trend.intercept(options)`: `anchor` ([docs](https://elicitjs.github.io/marks/trend.md))
- `edit.trend.interceptSpread(options)`: `anchor` ([docs](https://elicitjs.github.io/marks/trend.md))
- `edit.trend.slope(options)`: `anchor` ([docs](https://elicitjs.github.io/marks/trend.md))
- `edit.trend.slopeSpread(options)`: `anchor` ([docs](https://elicitjs.github.io/marks/trend.md))
- `edit.view.pan(options)`: `limit` ([docs](https://elicitjs.github.io/editing/axis.md))
- `edit.view.zoom(options)`: `factor`, `limit`, `minSpan`, `min`, `max`, `mode` ([docs](https://elicitjs.github.io/editing/axis.md))
- `edit.waffle.fill(options)` ([docs](https://elicitjs.github.io/marks/waffle.md))
- `edit.when.alt(options)` ([docs](https://elicitjs.github.io/editing.md))
- `edit.when.far(options)` ([docs](https://elicitjs.github.io/editing.md))
- `edit.when.modifier(options)` ([docs](https://elicitjs.github.io/editing.md))
- `edit.when.near(options)` ([docs](https://elicitjs.github.io/editing.md))
- `edit.when.nearWithin(options)` ([docs](https://elicitjs.github.io/editing.md))
- `edit.when.noAlt(options)` ([docs](https://elicitjs.github.io/editing.md))
- `edit.when.noModifier(options)` ([docs](https://elicitjs.github.io/editing.md))
- `edit.when.noShift(options)` ([docs](https://elicitjs.github.io/editing.md))
- `edit.when.plain(options)` ([docs](https://elicitjs.github.io/editing.md))
- `edit.when.shift(options)` ([docs](https://elicitjs.github.io/editing.md))

## constraints

Constraints are rules over the dataset. Each one rejects or repairs every edit.

Universal options: `table`.

- `constraints.clamp(options)`: `min`, `max`, `field` ([docs](https://elicitjs.github.io/constraints.md))
- `constraints.contain(options)`: `parent`, `child`, `maxDepth`, `maxChildren` ([docs](https://elicitjs.github.io/marks/hierarchy/containers.md))
- `constraints.count(options)`: `max`, `strategy` ([docs](https://elicitjs.github.io/constraints.md))
- `constraints.custom(options)` ([docs](https://elicitjs.github.io/constraints.md))
- `constraints.follow(options)`: `field`, `lead` ([docs](https://elicitjs.github.io/constraints.md))
- `constraints.maintainSum(options)`: `total`, `field`, `strategy` ([docs](https://elicitjs.github.io/constraints.md))
- `constraints.monotonic(options)`: `field`, `along`, `direction`, `series` ([docs](https://elicitjs.github.io/constraints.md))
- `constraints.ordering(options)`: `field`, `strategy` ([docs](https://elicitjs.github.io/constraints.md))
- `constraints.sets(options)`: `set`, `member`, `maxSets`, `minSets`, `maxMembers`, `minMembers`, `maxDepth`, `disjoint`, `subset` ([docs](https://elicitjs.github.io/marks/sets/containers.md))
- `constraints.snap(options)`: `step`, `origin`, `field` ([docs](https://elicitjs.github.io/constraints.md))
- `constraints.spacing(options)`: `field`, `min`, `series` ([docs](https://elicitjs.github.io/constraints.md))
- `constraints.symmetric(options)`: `field`, `about` ([docs](https://elicitjs.github.io/constraints.md))
- `constraints.unique(options)`: `field`, `max`, `strategy` ([docs](https://elicitjs.github.io/constraints.md))

## layout

Layouts arrange and space marks in pixel space after each edit, writing the settled boxes back to the data.

Universal options: `table`, `where`.

- `layout.column(options)`: `gap`, `in`, `stretch` ([docs](https://elicitjs.github.io/layout.md))
- `layout.custom(options)` ([docs](https://elicitjs.github.io/layout.md))
- `layout.dodge(options)`: `gap`, `in` ([docs](https://elicitjs.github.io/layout.md))
- `layout.grid(options)`: `columns`, `gap`, `in` ([docs](https://elicitjs.github.io/layout.md))
- `layout.hierarchy.contain(options)` ([docs](https://elicitjs.github.io/layout.md))
- `layout.network.compact(options)` ([docs](https://elicitjs.github.io/marks/network/layouts.md))
- `layout.network.flow(options)` ([docs](https://elicitjs.github.io/marks/network/layouts.md))
- `layout.network.force(options)` ([docs](https://elicitjs.github.io/marks/network/layouts.md))
- `layout.network.hub(options)` ([docs](https://elicitjs.github.io/marks/network/layouts.md))
- `layout.network.layered(options)` ([docs](https://elicitjs.github.io/marks/network/layouts.md))
- `layout.network.readable(options)` ([docs](https://elicitjs.github.io/marks/network/layouts.md))
- `layout.network.tree(options)` ([docs](https://elicitjs.github.io/marks/network/layouts.md))
- `layout.network.untangled(options)` ([docs](https://elicitjs.github.io/marks/network/layouts.md))
- `layout.pack(options)`: `gap`, `keep`, `in` ([docs](https://elicitjs.github.io/layout.md))
- `layout.row(options)`: `gap`, `in`, `stretch` ([docs](https://elicitjs.github.io/layout.md))
- `layout.sets.arrange(options)` ([docs](https://elicitjs.github.io/marks/sets/arrange.md))
- `layout.sets.contain(options)` ([docs](https://elicitjs.github.io/marks/sets/containers.md))
- `layout.tidy(options)`: `snap`, `gap`, `in` ([docs](https://elicitjs.github.io/layout.md))

## guides

Guides draw reference lines and interaction state. They never write data.

Universal options: `id`.

- `guides.annotate(options)`: `at`, `side`, `line`, `show`, `yield`, `width`, `fill`, `stroke`, `fontSize` ([docs](https://elicitjs.github.io/guides/annotate.md))
- `guides.cellGrid(options)`: `padding` ([docs](https://elicitjs.github.io/guides.md))
- `guides.crosshair(options)`: `x`, `y`, `readout`, `stroke`, `strokeDash`, `fontSize`, `format`, `touch` ([docs](https://elicitjs.github.io/guides/tooltips.md))
- `guides.custom(options)`: `tracksPointer` ([docs](https://elicitjs.github.io/guides.md))
- `guides.image(options)`: `src`, `x`, `y`, `fit`, `position`, `repeat`, `opacity` ([docs](https://elicitjs.github.io/guides/rules.md))
- `guides.options(options)`: `labelOffset`, `size`, `control` ([docs](https://elicitjs.github.io/guides.md))
- `guides.prompt(options)`: `y` ([docs](https://elicitjs.github.io/guides.md))
- `guides.proximity(options)`: `mark`, `stroke`, `strokeDash`, `strokeWidth`, `opacity` ([docs](https://elicitjs.github.io/guides/rules.md))
- `guides.quadrants(options)`: `xTitle`, `yTitle` ([docs](https://elicitjs.github.io/guides.md))
- `guides.region(options)`: `x`, `y`, `fill`, `opacity`, `stroke`, `label` ([docs](https://elicitjs.github.io/guides/rules.md))
- `guides.remaining(options)`: `field`, `total`, `unit`, `format`, `anchor`, `label`, `fill`, `fontSize` ([docs](https://elicitjs.github.io/guides/rules.md))
- `guides.rule(options)`: `x`, `y`, `stroke`, `strokeDash`, `strokeWidth`, `opacity`, `label` ([docs](https://elicitjs.github.io/guides/rules.md))
- `guides.sliderTrack(options)`: `format` ([docs](https://elicitjs.github.io/guides.md))
- `guides.tip(options)`: `mark`, `text`, `anchor`, `dx`, `dy`, `fill`, `stroke`, `fontSize`, `format`, `touch` ([docs](https://elicitjs.github.io/guides/tooltips.md))

## looks

Looks change how the finished chart is drawn: by hand, or through a shader. Experimental.

Universal options: `scope`.

- `looks.cartoon(options)`: `levels`, `outline`, `ink` ([docs](https://elicitjs.github.io/looks.md))
- `looks.custom(options)`: `uniforms`, `seed` ([docs](https://elicitjs.github.io/editing/gestures.md))
- `looks.halftone(options)`: `size`, `angle` ([docs](https://elicitjs.github.io/looks.md))
- `looks.rough(options)`: `roughness`, `fill`, `seed` ([docs](https://elicitjs.github.io/looks.md))
- `looks.sketch(options)`: `amount`, `grain`, `seed` ([docs](https://elicitjs.github.io/looks.md))

## widgets

Widgets are complete survey instruments. Each returns a spec.

- `widgets.allocation(options)` ([docs](https://elicitjs.github.io/widgets.md))
- `widgets.architecture(options)` ([docs](https://elicitjs.github.io/widgets.md))
- `widgets.cardSort(options)` ([docs](https://elicitjs.github.io/widgets.md))
- `widgets.causalMap(options)` ([docs](https://elicitjs.github.io/widgets.md))
- `widgets.classDiagram(options)` ([docs](https://elicitjs.github.io/widgets.md))
- `widgets.conceptMap(options)` ([docs](https://elicitjs.github.io/widgets.md))
- `widgets.dataModel(options)` ([docs](https://elicitjs.github.io/widgets.md))
- `widgets.decisionTree(options)` ([docs](https://elicitjs.github.io/widgets.md))
- `widgets.flowchart(options)` ([docs](https://elicitjs.github.io/widgets.md))
- `widgets.histogram(options)` ([docs](https://elicitjs.github.io/widgets.md))
- `widgets.interval(options)` ([docs](https://elicitjs.github.io/widgets.md))
- `widgets.kanban(options)` ([docs](https://elicitjs.github.io/widgets.md))
- `widgets.labeledValue(options)` ([docs](https://elicitjs.github.io/widgets.md))
- `widgets.likert(options)` ([docs](https://elicitjs.github.io/widgets.md))
- `widgets.lineCone(options)` ([docs](https://elicitjs.github.io/widgets.md))
- `widgets.matrix(options)` ([docs](https://elicitjs.github.io/widgets.md))
- `widgets.multipleChoice(options)` ([docs](https://elicitjs.github.io/widgets.md))
- `widgets.phases(options)` ([docs](https://elicitjs.github.io/widgets.md))
- `widgets.probabilityTokens(options)` ([docs](https://elicitjs.github.io/widgets.md))
- `widgets.ranking(options)` ([docs](https://elicitjs.github.io/widgets.md))
- `widgets.region(options)` ([docs](https://elicitjs.github.io/widgets.md))
- `widgets.sequence(options)` ([docs](https://elicitjs.github.io/widgets.md))
- `widgets.slider(options)` ([docs](https://elicitjs.github.io/widgets.md))
- `widgets.stateMachine(options)` ([docs](https://elicitjs.github.io/widgets.md))
- `widgets.swimlanes(options)` ([docs](https://elicitjs.github.io/widgets.md))
- `widgets.thermometer(options)` ([docs](https://elicitjs.github.io/widgets.md))
- `widgets.whiteboard(options)` ([docs](https://elicitjs.github.io/widgets.md))

## format

Formatters turn a value into a string for a label or an axis.

- `format.number(options)` ([docs](https://elicitjs.github.io/json.md))
- `format.percent(options)` ([docs](https://elicitjs.github.io/json.md))
- `format.prefix(options)` ([docs](https://elicitjs.github.io/json.md))
- `format.si(options)` ([docs](https://elicitjs.github.io/json.md))
- `format.suffix(options)` ([docs](https://elicitjs.github.io/json.md))
- `format.time(options)` ([docs](https://elicitjs.github.io/json.md))
