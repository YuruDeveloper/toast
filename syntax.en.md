# Toast syntax

Toast is a declarative language. The source contains all of a PCB, and the language checks part ratings, logic levels and creepage. This document is a syntax draft for the first implementation. There is no parser yet.

The Korean version, [syntax.md](syntax.md), is the reference. If the two versions do not agree, the Korean version is correct.

Related repositories:
- OpenPE: https://github.com/Open-Power-Electronics/OpenPE (Toast will fork it and put its command-line entry point in the fork)
- atopile: https://github.com/atopile/atopile (a code-based circuit tool that we compared)
- tscircuit: https://github.com/tscircuit/tscircuit (a code-based circuit tool that we compared)

## 1. Principles

- Toast is a declarative language that contains all of a PCB in the source. Parts, connections, placement, trace paths, holes, copper zones and slots are all in the source.
- The same source always gives the same board (determinism).
- There is no inheritance. You reuse a block only by composition: you put it inside a different block.
- There are two kinds of value statements. A **set** (`=`) occurs only one time for each target. A **requirement** (`in`, `<=`, `>=`, `<`, `>`) can occur many times, and all requirements must be true. Requirements make an intersection, and their sequence has no effect.
- If the intersection of the requirements on a target is empty, it is an error, also when the target has no value yet. Some requirements can have bounds that Toast cannot calculate yet, for example an expression that uses a different property with no value. Then Toast gives an error if the calculated requirements alone prove that the intersection is empty. The other requirements stay "not run". An unknown bound in one line does not hide a known contradiction in a different line.
- Toast does not ignore errors. These stop the build:
    - an unknown keyword,
    - a value with an incorrect unit,
    - a value set two times,
    - a name that does not exist.

## 2. Kinds of statements

| Function | Form | Example |
|---|---|---|
| Type definition | keyword first | `interface Spi3V3 { ... }`, `line SignalLine { ... }`, `block SafeHeaterSwitch { ... }`, `board ToastOven { ... }` |
| Instance | type name first | `MAX31856 chip`, `SignalLine spiSck = { ... }`, `Hole outHole = { ... }` |
| External connection point | `port` + (`flip`) + type + name | `port Spi3V3 spi`, `port flip Spi3V3 spi` |
| Property value | name `=` value, or name + requirement operator + value | `width = 3mm`, `voltage_rating >= 16V` |
| Pin declaration | direction + list of names (+ `:` property values) | `out sck, mosi, cs : voh = 2.9V to 3.3V, vih = 2.0V` |
| Action | keyword + arguments | `place ...`, `connect ...`, `between(...) { ... }`, `func Check() { ... }` |

- Use `=` to set a property value in all locations: type definitions, instances and board settings. A property line with a name and a value but no `=` and no requirement operator is a syntax error.
- An action keyword is not an assignment. Property values and requirements inside an action (the body of `between`, and the text after `:` in a pin declaration) follow the rule above.
- Refer to a physical pin of a part as `part.pin(NAME)`. Refer to a port of a block or a module as `block.port`.
- A type name starts with a capital letter. This is also true for standard types (`Hole`, `Zone`, `Cut`, `Resistor`, `Capacitor` and others).
- Write the values of an instance in `= { ... }`. If there are no values, do not write `= { }`.
- To write more than one value in a line, separate them with `;` inside `{ }`, and with `,` after the `:` of a pin declaration.

## 3. Values, units and ranges

```toast
Resistor r_pullup = {
    resistance = 4.7kohm +/- 1%            # set once: the range 4.653kohm to 4.747kohm
    resistance in 2.2kohm to 10kohm        # requirement, passes
    resistance <= 4.7kohm                  # requirement, fails: upper end is 4.747kohm
}
```

- A tolerance is `+/- 1%`. A range is `A to B`. Toast does not use `..`.
- A value with a tolerance is a range. A range value has `.min` and `.max` (`power.vcc.max`).
- A requirement on a range must be true for all of the range. In `A in B`, if A is a range, all of A must be inside B. The line `resistance <= 4.7kohm` above fails, because the upper end of the range, 4.747kohm, is more than 4.7kohm.
- An angle is `45deg`. Use `%` only for tolerances.
- Write calculations as usual arithmetic expressions (`1.5 * power.vcc.max`).

## 4. Interfaces

```toast
interface Spi3V3 {
    out sck, mosi, cs : voh = 2.9V to 3.3V, vih = 2.0V
    in  miso          : voh = 2.9V to 3.3V, vih = 2.0V
}

interface Power3V3    { line supply; vcc = 3.0V to 3.6V }
interface Power5V     { line supply; vcc = 4.75V to 5.25V }
interface LogicOut3V3 { out line : voh = 2.9V to 3.3V }
interface LogicIn3V3  { in  line : vih = 2.0V }
interface LogicIn5V   { in  line : vih = 3.5V }
```

- Each pin has a direction (`in` or `out`), as seen from the block.
- `voh` of a pin is the high voltage that the driver of the line guarantees. `vih` is the minimum voltage that the receiver reads as high. When a pin has both values, the block at each end of the line can find its own value.
- `voh` and `vih` are standard properties that Toast declares in advance for all pins with a direction. If you do not write a value, the property has "no value". This is not the "undeclared name" error of section 6. `LogicOut3V3` above has a pin with no `vih` value.
- `port flip Type name` receives the interface with each `in` and `out` changed to the opposite direction. The block uses the value for the new direction: a pin that becomes `out` uses `voh`, and a pin that becomes `in` uses `vih`. For SPI, the controller side uses `port Spi3V3 spi`, and the peripheral side uses `port flip Spi3V3 spi`.
- Toast checks voltages for each net. The `voh.min` of the driver pin must be equal to or more than the `vih` of each receiver pin. With the definitions above, `LogicOut3V3` has voh.min 2.9V and `LogicIn5V` has vih 3.5V. Thus it is an error to connect them. If the driver has no `voh` value or a receiver has no `vih` value, the comparison does not pass. It counts as "not run". For example, if you connect `port LogicOut3V3 a` and `port flip LogicOut3V3 b`, the receiver b has no `vih` value. The check is "not run", the result is `underbaked`, and compile refuses the board.
- A `Power` interface has no direction and only one line, `supply`. You can connect an interface with only one line (`Power5V`, `LogicIn5V` and others) directly to a pin (`connect coil_power, driver.pin(VCC)`).

## 5. Line types

```toast
line SignalLine { copper = 1oz; width = 0.25mm }
line MainsLine  { copper = 2oz; width = 3mm; class = mains }
```

Safety requirements (`between`) select their targets by `class`.

## 6. Blocks

```toast
block ThermocoupleFrontEnd {
    port flip Spi3V3 spi               # the chip is the SPI peripheral
    port Power3V3    power
    port LogicOut3V3 fault

    MAX31856 chip
    Capacitor c_dec = {
        capacitance    = 100nF +/- 20%
        voltage_rating = 16V
        voltage_rating >= 1.5 * power.vcc.max
    }

    place chip  at (0mm, 0mm) rotate 0deg
    place c_dec right_of chip.pin(VDD) by 1.5mm rotate 90deg

    connect spi.sck,  chip.pin(SCK)
    connect spi.mosi, chip.pin(SDI)
    connect spi.cs,   chip.pin(CS)
    connect spi.miso, chip.pin(SDO)
    connect power,    chip.pin(VDD)
    connect power,    c_dec.pin(1)
    connect fault,    chip.pin(FAULT)
}

block SafeHeaterSwitch {
    port Mains      ac_in
    port LogicIn3V3 pwm                # SSR control
    port LogicIn5V  enable             # input of the relay driver, not the coil
    port Power5V    coil_power
    port HeaterOut  heater

    SolidStateRelay ssr    = { current_rating = 25A }
    RelayDriver     driver = { flyback_diode = yes }
    MechanicalRelay master = {
        coil           = 5V
        coil_operate   = 3.75V to 6.5V
        contact_rating = 10A
    }
    Fuse            fuse   = { rating = 6.3A }

    connect ac_in.live,      fuse.pin(A)
    connect fuse.pin(B),     master.pin(COM)
    connect master.pin(NO),  ssr.pin(LOAD_IN)
    connect heater,          ssr.pin(LOAD_OUT)
    connect pwm,             ssr.pin(CTRL)
    connect enable,          driver.pin(IN)
    connect coil_power,      driver.pin(VCC)
    connect driver.pin(OUT), master.pin(COIL)

    func Check() {
        tag ssr_margin : ssr.current_rating >= 3 * ac_in.load_current.max
        tag coil_match : coil_power.vcc in master.coil_operate
        fuse.rating < master.contact_rating
    }
}
```

- A block contains parts, other blocks, lines, holes, `place` and `connect`. A `place` inside a block is relative to the block origin. The `place` of the board puts the block origin on the board.
- A port is an alias for real pins inside the block. Each port must resolve to physical pins of parts through `connect` inside the block. A port that does not resolve is an error. Toast does not connect pins only because their names are the same.
- The direction of a port pin (after `flip`) must agree with the role of the physical pin that it resolves to. An `out` port pin must resolve to an output pin, and an `in` port pin must resolve to an input pin. If they do not agree, it is an error. The part library gives the role of each physical pin. If the library gives no role for a pin, the pin uses the direction of the port.
- `func Check()` does not set values. It only finds true or false. When you use the block again on a different board, its checks go with it.
- If you put `tag name :` before a check line, the failure message shows that name. If not, the message shows the line number.
- An expression is true or false, and a check ran or did not run. If Toast cannot calculate an expression because a declared property has no value (`ac_in.load_current` above), the check is "not run". If an expression reads an undeclared name (a typo), it is an error, not "not run".
- `coil_match` checks that all of the supply range is inside the operating range of the coil. The supply range is 4.75V to 5.25V. The operating range of the coil is 3.75V to 6.5V. This range is only an example to show the form. It does not come from a datasheet.

## 7. Holes, zones and slots

```toast
Hole outHole = { drill = 1mm; span = top to bottom; plated = yes }
Zone gndPour = { net = gnd; layer = bottom; area = board.outline shrink 0.5mm }
Cut  mainsSlot = { width = 1mm; path = { (52mm, 0mm) heading north, 22mm line, 90deg left, 8mm line } }
```

- A hole has the reference points `north`, `south`, `east`, `west` and `center`.
- A path that starts at a coordinate (`Cut`) uses `heading` for its start direction. A direction is one of eight directions at multiples of 45 degrees, for example `north` and `northeast`.

## 8. Trace paths

```toast
SignalLine spiSck = {
    frontend.chip.pin(SCK),        # start; heading = pad outward direction
    5mm line,                      # straight segment
    45deg right,                   # turn clockwise
    1mm line,
    outHole.south                  # end point, must match exactly
}

SignalLine spiMosi = {
    frontend.chip.pin(SDI),
    2mm line,
    reach outHole2.north           # computed: straight first, then diagonal
}

MainsLine heaterFeed = {
    switch.ssr.pin(LOAD_OUT),
    8mm line,
    arc 90deg left radius 3mm,
    via feedVia,                   # next segment on the other layer
    reach connector.pin(HEATER) diagonal_first
}
```

- The `{ }` of a line instance is the path. A path is a list: a start point, steps and an end point. The start direction is the outward direction of the start pad.
- A step is a straight segment (`5mm line`), a turn (`45deg right` or `left`), an arc (`arc ... radius ...`) or a layer change (`via name`).
- A full path (a path that you write to the end, with no `reach`) must meet its end point exactly. If it does not, it is an error. Section 9 gives the meaning of "exactly".
- `reach` goes from the current position P to the end point T with one straight segment and one 45-degree diagonal segment. Toast calculates the segments as follows:
    - Let T − P = (x, y) and m = min(|x|, |y|).
    - The diagonal segment is d = (sgn(x)·m, sgn(y)·m). The straight segment is s = (x, y) − d. The straight segment is parallel to a board axis, and no segment goes past the end point.
    - By default (straight first), the path turns at P + s. With `diagonal_first`, it turns at P + d.
    - Toast does not make segments of length zero. If P = T, there is no new segment.
- `reach` does not keep the current direction, and it does not align the last segment with the end pad. A turn of more than 90 degrees gives a warning, as for all other turns. Toast also gives a warning if the angle between the last segment and the axis of the end pad (a line with no direction) is more than 45 degrees. An angle of exactly 45 degrees gives no warning. An end point with no axis, for example a round hole, gives no such warning.
- The first implementation supports only multiples of 45 degrees for turns, arc angles, part rotations, the outward directions of library pads, and `heading`. At the first angle that is not supported, Toast stops with an error. The error is the same in a full path and in `reach`.
- The `angles` setting of the board limits turns to multiples of that angle (with `angles = 90deg`, only right angles). In the first implementation, the smallest value is `45deg`. This limit also applies to turns that `reach` makes. For example, a default `reach` that moves (3mm, 1mm) more while it goes east turns 45 degrees, so it is an error with `angles = 90deg`. A `reach` with no turn passes, for example a `reach` that ends with one diagonal segment in the current direction.

## 9. Coordinates

- The `origin` of the board sets the origin and the axes. The unit is mm.
- Coordinates, lengths and radii in the source are finite decimals, so they are rational numbers. With the 45-degree limit of section 8, all coordinates of points and directions have the form a + b√2 (a and b are rational). This form is closed under addition, subtraction, multiplication and division. Toast can find equality and order of these values exactly, with no rounding error.
    - These all stay in this form:
        - the ends of straight segments,
        - rotations by multiples of 45 degrees,
        - the centers, end points and next directions of arcs at multiples of 45 degrees,
        - the turn points of `reach`.
    - The middle point of an arc (the middle point of a 45-degree arc contains cos 22.5°) and a general distance between two points (for example √5) can be outside this form. Distance requirements compare squares, because both values are not negative.
- Toast rounds to manufacturing coordinates (integer nm) only one time, as the last step of `toast compile`. A value of exactly 0.5nm rounds away from zero. The same exact coordinate always gives the same integer, so connected points stay connected in the manufacturing files.
- But different points can touch after rounding. Thus Toast runs the connection check and the distance checks of section 10 again on the rounded manufacturing shapes. The number of rounding steps does not increase.

## 10. Board

```toast
board ToastOven {
    size   = 80mm x 60mm
    origin = bottom_left           # x to the right, y up, unit mm
    layers = 2
    angles = 45deg
    default line = SignalLine

    ThermocoupleFrontEnd frontend
    Esp32Module          mcu
    SafeHeaterSwitch     switch
    Watchdog             wdt  = { timeout = 1.6s }
    AcDcModule           psu  = { vout = 5V; power = 3W }
    AndGate              gate = { inverted_input = b }
    HeaterTerminal       connector

    place frontend at (12mm, 40mm) rotate 0deg  side top
    place mcu      at (40mm, 30mm) rotate 90deg side top

    connect frontend.spi,   mcu.spi
    connect wdt.ok,         gate.a
    connect frontend.fault, gate.b
    connect gate.y,         switch.enable
    connect mcu.pwm,        switch.pwm
    connect psu.dc,         switch.coil_power
    connect switch.heater,  connector.pin(HEATER)

    between(class mains, class lv) {
        clearance >= 3mm
        creepage  >= 6mm
    }

    # lines, holes and vias follow (omitted here)
}
```

- There are two kinds of placement: absolute coordinates (`at`) and relative to a different part (`right_of ... by`). If you follow the references, you must get to absolute coordinates at the end. A reference back to itself (A relative to B, B relative to A) is an error. A chain that ends at a reference point with no coordinates is also an error. Toast does not add an origin of its own.
- `connect` is a logical connection. Toast checks it as follows:
    - Resolve all ports to physical pins (section 6).
    - On the physical pins, follow the groups that `connect` makes, and the groups that copper connects (with layers, plating and vias), to the end. Each gives connected components.
    - The two sets of connected components must be the same. Pins that `connect` groups but copper does not connect are an error. Pins that copper connects but `connect` does not group (a short circuit) are also an error.
- A net of pins with a direction must have exactly one driver pin (`out`). Two or more drivers are a driver conflict. No driver means that nothing drives the net. Both are errors. Toast checks each net, not each connected pair, so it also finds two outputs that meet through one input. `Power` nets have no direction, so this check does not apply to them.
- `between(A, B)` is a distance requirement between two targets. It checks the drawn shapes. If A or B selects no target, Toast gives a warning. The numbers above are only examples to show the form. They are not values from a standard.
- `default line` applies to lines that do not name a line type.

## 11. Commands and messages

```
$ toast lint
burned: creepage 4.2mm < 6.0mm between MAINS and LV_5V (board.tst:29)
burned: frontend.spi.sck is out but chip.pin(SCK) is an input (frontend.tst:16)
burned: switch.coil_match: coil_power.vcc 4.75V to 5.25V not in master.coil_operate 9.0V to 15.6V (switch.tst:28)
burned: switch.Check line 29: fuse.rating 12A < master.contact_rating 10A is false (switch.tst:29)
burned: connect wdt.ok, gate.a: no copper path (board.tst:20)
burned: line spiSck ends 0.31mm from outHole.south (board.tst:52)
warn:   line heaterFeed turns 135deg at (61.0mm, 18.0mm), acute corner (board.tst:70)
        1 check not run (no load_current for ac_in)

$ toast lint
underbaked: 1 check not run (no load_current for ac_in)

$ toast compile
refused: lint is underbaked (1 check not run)

$ toast lint
well done

$ toast compile
done! toast is now a baked board
```

- The first run above collects messages that one board can get. Each line is an example of one mistake:
    - Second line: `ThermocoupleFrontEnd` used `port Spi3V3 spi` instead of `port flip`.
    - Third line: a relay with a 12V coil was selected by mistake (its operating range is assumed to be 9.0V to 15.6V).
    - Fourth line: a 12A fuse was selected by mistake (there is no tag, so the message shows the line number).
    - Fifth line: there is no trace from the watchdog output to the gate input.
- For the line numbers, `board ToastOven` of section 10, and `block ThermocoupleFrontEnd` and `block SafeHeaterSwitch` of section 6, are each one file. The count starts at the first line and includes empty lines. `board.tst:52` and `:70` are in the trace part of the board file, which section 10 omits. The extension `.tst` is temporary.
- `burned` is a failure. The message gives the facts: which check failed, on which target, and by how much. The errors that stop the build (section 1), name errors and the connection errors of section 10 are also failures.
- Each run gives one final state. If there is one or more failures, the state is `burned`, and the number of checks that did not run follows below it. If there are no failures but one or more checks did not run, the state is `underbaked`. If all checks ran and all passed, the state is `well done`. Warnings do not change the final state.
- If an external checker (KiCad DRC, section 12) gives no result, its check counts as "not run".
- `toast compile` makes a board only when the state is `well done`. It refuses the board when the state is `burned` or `underbaked`.

## 12. Tools

- Fork OpenPE (Apache-2.0) and put the Toast command-line entry point in the fork. The Project model and the validators of OpenPE stay in the fork.
- The rating and derating check is a parallel check, separate from the OpenPE DRC. Its input format will be public, so a KiCad project and Toast can make the same input.
- The OpenPE DRC does not check creepage. For the first few boards, the KiCad DRC (the `creepage` constraint, from KiCad 9.0) does a second check.
- The first target board is a reflow controller for a toaster oven.

## 13. Not decided yet

- The file extension.
- Rule layers as in CSS (`@layer`). Now that the source contains all of the board, `default line` is the only location where one rule of many wins.
- The form of compile-time pure functions that give a set of declarations (first draft: `@fn StatusLed(...) -> block`) in the keyword style.
- The safety logic check `interlock` (the relay coil is on only when the watchdog is OK and FAULT is inactive): a check in `func Check()`, or a separate statement. This check must extract logic from the netlist, so the implementation is a larger problem than the form.
- Where net names come from. `net = gnd` in section 7 and `MAINS` and `LV_5V` in the messages are not defined yet. It is also not decided which lines get `class lv`.
- The lines of the `Mains` and `HeaterOut` interfaces, and the form of a property that is declared with no value (`load_current`).
- Support for angles that are not multiples of 45 degrees (after the first implementation). It needs a different number representation, sign comparison and a final rounding rule.
- Whether a rounded arc stays on its circle. A 45-degree arc with its center at the origin and a radius of 1mm has the exact end point (500000√2, 500000√2) nm. This rounds to (707107, 707107). The squared distance from this point to the center is 1,000,000,618,898 nm². This is more than the squared radius, 10¹² nm², by about 0.31nm in distance. The connection does not break. But in an output format that writes an arc as a center and two end points, the two radii are different. We did not examine how programs that read such a file handle this difference. When we select the output format, we will also select one of two methods:
    - write the arc as rounded start, middle and end points,
    - calculate the center again from the rounded end points.
- A `toast explain` command that shows which rules won and which lost.
- The list of units and the rules for unit calculations.
- A formal definition in logic and set theory.

## 14. Problems that we keep

| Counterexample | Frequency | Result | Decision |
|---|---|---|---|
| `reach` does not match the direction into the end pad | frequent on SMD pads | the trace connects, but it goes into the side of the pad | No change: if `reach` also had to agree with the direction, there would be more rules and more `reach` failures. Only the warning of section 8 applies |

## 15. Items for the part library

- The pin names of parts in the examples (`SCK`, `SDI`, `SDO`, `CS`, `VDD`, `FAULT`, `COM`, `NO`, `COIL`, `CTRL` and others) and the port names of modules (`mcu.pwm`, `psu.dc`, `gate.y` and others) are names that the part library will define. This document does not define them, and we did not compare them with datasheets.
- The ratings, operating ranges and distances in the examples only show the form. They do not come from standards or datasheets.
