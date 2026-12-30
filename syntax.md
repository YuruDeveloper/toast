# Toast 문법

Toast는 PCB 보드 전체를 소스로 그리고, 정격, 로직 레벨, 연면거리를 언어 안에서 검사하는 선언형 언어입니다. 이 문서는 첫 구현을 위한 문법 초안입니다. 아직 파서는 없습니다.

관련 저장소:
- OpenPE: https://github.com/Open-Power-Electronics/OpenPE (포크해서 Toast의 명령줄 진입점을 둘 곳)
- atopile: https://github.com/atopile/atopile (비교한 코드 기반 회로 도구)
- tscircuit: https://github.com/tscircuit/tscircuit (비교한 코드 기반 회로 도구)

## 1. 원칙

- Toast는 PCB 보드 전체를 소스로 그리는 선언형 언어입니다. 부품, 연결, 배치, 배선 경로, 구멍, 면, 절연 홈이 모두 소스에 있습니다.
- 같은 소스에서는 늘 같은 보드가 나옵니다(결정론).
- 상속은 없습니다. 재사용은 블록을 다른 블록 안에 넣는 조합으로만 합니다.
- 값은 두 종류로 적습니다. **정하기**(`=`)는 한 대상에 한 번만 쓰고, **요구**(`in`, `<=`, `>=`, `<`, `>`)는 몇 번이든 쓰며 모두 참이어야 합니다. 요구끼리는 교집합이 되고 순서와 상관없습니다.
- 한 대상에 걸린 요구의 교집합이 공집합이면, 값을 아직 정하지 않았더라도 오류입니다. 요구 가운데 일부의 경계가 아직 계산되지 않으면(예: 아직 값이 없는 다른 속성을 쓰는 식), 계산된 요구만으로 공집합이 증명될 때 오류를 내고 나머지 요구는 돌지 못함으로 남깁니다. 앞줄이 미정이라고 뒷줄의 확정된 모순을 넘기지 않습니다.
- 모르는 키워드, 단위가 틀린 값, 두 번 정한 값, 없는 이름은 조용히 넘기지 않고 오류로 멈춥니다.

## 2. 문장의 종류

| 하는 일 | 모양 | 예 |
|---|---|---|
| 타입 정의 | 키워드를 앞에 | `interface Spi3V3 { ... }`, `line SignalLine { ... }`, `block SafeHeaterSwitch { ... }`, `board ToastOven { ... }` |
| 인스턴스 | 타입 이름을 앞에 | `MAX31856 chip`, `SignalLine spiSck = { ... }`, `Hole outHole = { ... }` |
| 바깥 연결점 | `port` + (`flip`) + 타입 + 이름 | `port Spi3V3 spi`, `port flip Spi3V3 spi` |
| 속성 값 | 이름 `=` 값, 또는 이름 + 요구 연산자 + 값 | `width = 3mm`, `voltage_rating >= 16V` |
| 핀 선언 | 방향 + 이름 목록 (+ `:` 속성 값) | `out sck, mosi, cs : voh = 2.9V to 3.3V, vih = 2.0V` |
| 동작 | 키워드 + 인자 | `place ...`, `connect ...`, `between(...) { ... }`, `func Check() { ... }` |

- 속성 값은 타입 정의, 인스턴스, 보드 설정 어디에서든 `=`로 정합니다. 이름과 값만 있고 `=`나 요구 연산자가 없는 속성 줄은 문법 오류입니다.
- 동작 키워드 자체는 대입이 아닙니다. 동작 안에 들어간 속성 값과 요구(`between` 본문, 핀 선언의 `:` 뒤)는 위 규칙을 그대로 따릅니다.
- 부품의 물리 핀은 `부품.pin(이름)`으로, 블록과 모듈의 포트는 `블록.포트`로 부릅니다.
- 타입 이름은 대문자로 시작합니다. 표준 타입(`Hole`, `Zone`, `Cut`, `Resistor`, `Capacitor` 등)도 같습니다.
- 인스턴스의 값은 `= { ... }` 안에 적습니다. 값이 없으면 `= { }`를 생략합니다.
- 한 줄에 값을 여럿 적을 때는 `{ }` 안에서는 `;`로, 핀 선언의 `:` 뒤에서는 `,`로 나눕니다.

## 3. 값, 단위, 범위

```toast
Resistor r_pullup = {
    resistance = 4.7kohm +/- 1%            # set once: the range 4.653kohm to 4.747kohm
    resistance in 2.2kohm to 10kohm        # requirement, passes
    resistance <= 4.7kohm                  # requirement, fails: upper end is 4.747kohm
}
```

- 공차는 `+/- 1%`, 범위는 `A to B`입니다(`..`는 쓰지 않음).
- 공차가 붙은 값은 범위입니다. 범위 값에는 `.min`과 `.max`가 있습니다(`power.vcc.max`).
- 범위에 요구를 걸면 범위 전체가 요구를 지켜야 합니다. `A in B`에서 A가 범위이면 A가 B 안에 통째로 들어야 합니다. 위 `resistance <= 4.7kohm` 줄은 범위의 위 끝 4.747kohm이 4.7kohm보다 커서 실패합니다.
- 각도는 `45deg`입니다. `%`는 공차에만 씁니다.
- 계산식은 일반 산술식으로 적습니다(`1.5 * power.vcc.max`).

## 4. 인터페이스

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

- 핀마다 방향(`in`, `out`)을 블록 쪽에서 본 방향으로 적습니다.
- 핀의 `voh`는 그 선을 구동하는 쪽이 보장하는 높음 전압이고, `vih`는 받는 쪽이 높음으로 읽는 최소 전압입니다. 한 핀에 둘을 함께 적어 두면, 어느 쪽 끝에 선 블록이든 자기 쪽 값을 찾을 수 있습니다.
- `voh`와 `vih`는 방향이 있는 모든 핀에 미리 선언된 표준 속성입니다. 적지 않으면 "값 없음"이고, 6절의 "선언되지 않은 이름" 오류가 아닙니다. 위 `LogicOut3V3`는 `vih` 값이 없는 핀입니다.
- `port flip 타입 이름`은 그 인터페이스의 `in`과 `out`을 모두 뒤집어 받습니다. 블록은 뒤집힌 방향에 맞는 값을 씁니다. `out`이 된 핀은 `voh`를, `in`이 된 핀은 `vih`를 씁니다. SPI라면 컨트롤러 쪽은 `port Spi3V3 spi`, 주변기기 쪽은 `port flip Spi3V3 spi`입니다.
- 전압 검사는 넷마다 합니다. 구동하는 핀의 `voh.min`이 받는 핀 모두의 `vih` 이상이어야 합니다. 위 정의로는 `LogicOut3V3`(voh.min 2.9V)를 `LogicIn5V`(vih 3.5V)에 이으면 오류입니다. 구동 쪽의 `voh`와 받는 쪽의 `vih` 중 하나라도 값이 없으면 그 비교는 통과로 치지 않고 돌지 못함으로 셉니다. 예를 들어 `port LogicOut3V3 a`와 `port flip LogicOut3V3 b`를 이으면 받는 쪽 b에 `vih` 값이 없으므로 돌지 못함이고, 결과는 `underbaked`이며 compile은 거부됩니다.
- `Power` 인터페이스에는 방향이 없고, 선이 `supply` 하나입니다. 선이 하나뿐인 인터페이스(`Power5V`, `LogicIn5V` 등)는 핀에 바로 이을 수 있습니다(`connect coil_power, driver.pin(VCC)`).

## 5. 배선 종류

```toast
line SignalLine { copper = 1oz; width = 0.25mm }
line MainsLine  { copper = 2oz; width = 3mm; class = mains }
```

`class`는 안전 요구(`between`)가 고르는 대상입니다.

## 6. 블록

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

- 블록 안에 부품, 다른 블록, 배선, 구멍, `place`, `connect`를 넣습니다. 블록 안의 `place`는 블록 원점 기준이고, 보드의 `place`가 블록 원점을 놓습니다.
- 포트는 블록 안의 실제 핀을 가리키는 별칭입니다. 모든 포트는 블록 안의 `connect`로 부품의 물리 핀까지 풀려야 하고, 풀리지 않은 포트는 오류입니다. 이름이 같다고 짐작해서 잇지 않습니다.
- 포트 핀의 방향(`flip`을 적용한 뒤)은 그 포트가 풀리는 물리 핀의 역할과 같아야 합니다. `out` 포트 핀은 출력 핀으로, `in` 포트 핀은 입력 핀으로 풀려야 하고, 다르면 오류입니다. 물리 핀의 역할은 부품 라이브러리가 줍니다. 라이브러리가 역할을 주지 않는 핀은 포트의 방향을 그대로 씁니다.
- `func Check()`는 값을 정하지 않고 참과 거짓만 판정합니다. 블록을 다른 보드에서 다시 쓰면 검사도 함께 따라갑니다.
- 검사 줄에 `tag 이름 :`을 붙이면 실패 메시지에 그 이름이 나오고, 없으면 줄 번호가 나옵니다.
- 식의 값은 참이나 거짓이고, 검사는 돌았거나 돌지 못했습니다. 선언된 속성에 값이 없어서(위에서 `ac_in.load_current`) 식을 계산할 수 없으면 돌지 못함입니다. 선언되지 않은 이름을 읽으면(오타) 돌지 못함이 아니라 오류입니다.
- `coil_match`는 공급 범위 전체(4.75V to 5.25V)가 코일 동작 범위(3.75V to 6.5V) 안에 드는지 봅니다. 동작 범위 값은 형식을 보이려는 예시이며 데이터시트에서 가져오지 않았습니다.

## 7. 구멍, 면, 절연 홈

```toast
Hole outHole = { drill = 1mm; span = top to bottom; plated = yes }
Zone gndPour = { net = gnd; layer = bottom; area = board.outline shrink 0.5mm }
Cut  mainsSlot = { width = 1mm; path = { (52mm, 0mm) heading north, 22mm line, 90deg left, 8mm line } }
```

- 구멍에는 `north`, `south`, `east`, `west`, `center` 기준점이 있습니다.
- 좌표에서 시작하는 경로(`Cut`)는 `heading`으로 출발 방향을 적습니다. 방향은 `north`, `northeast`처럼 45도 배수의 여덟 방향입니다.

## 8. 배선 경로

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

- 배선 인스턴스의 `{ }` 안은 경로 자체입니다. 경로는 출발점, 단계들, 도착점의 목록입니다. 출발 방향은 출발 패드가 바깥을 보는 방향입니다.
- 단계는 직선(`5mm line`), 꺾기(`45deg right` 또는 `left`), 원호(`arc ... radius ...`), 층 바꾸기(`via 이름`)입니다.
- 끝까지 적은 경로는 끝이 도착점과 정확히 만나야 하고, 어긋나면 오류입니다. "정확히"의 뜻은 9절에 적었습니다.
- `reach`는 지금 위치 P에서 도착점 T까지 직선 하나와 45도 대각선 하나로 갑니다. 구간을 이렇게 정합니다.
    - T − P = (x, y), m = min(|x|, |y|)로 둡니다.
    - 대각선 구간은 d = (sgn(x)·m, sgn(y)·m), 직선 구간은 s = (x, y) − d입니다. 직선은 보드 축에 나란하고, 어느 구간도 도착점을 지나치지 않습니다.
    - 기본(직선 먼저)은 P + s에서 꺾고, `diagonal_first`는 P + d에서 꺾습니다.
    - 길이가 0인 구간은 만들지 않습니다. P = T이면 새 구간이 없습니다.
- `reach`는 지금 진행 방향을 잇지 않고, 마지막 구간을 도착 패드의 축에 맞추지도 않습니다. 진행 방향을 90도보다 크게 돌리는 꺾임은 다른 꺾기와 같이 경고입니다. 마지막 구간과 도착 패드의 축(방향 없는 직선)이 이루는 각이 45도보다 크면 경고합니다. 정확히 45도는 경고하지 않습니다. 둥근 구멍처럼 축이 없는 도착점은 이 경고를 하지 않습니다.
- 첫 구현은 꺾기, 원호의 각도, 부품 회전, 라이브러리 패드의 바깥 방향, `heading`을 45도 배수만 지원합니다. 지원하지 않는 각도가 처음 나오는 자리에서, 끝까지 적은 경로든 `reach`든 같은 오류로 멈춥니다.
- 보드의 `angles` 설정은 꺾기를 그 각도의 배수로 더 좁힙니다(`angles = 90deg`면 직각만). 첫 구현에서 고를 수 있는 가장 작은 값은 `45deg`입니다. 이 제한은 `reach`가 만든 꺾임에도 똑같이 적용합니다. 예를 들어 동쪽으로 진행하다 (3mm, 1mm)만큼 더 가는 기본 `reach`는 45도 꺾이므로 `angles = 90deg`에서 오류입니다. 진행 방향과 같은 대각선 한 구간으로 끝나는 `reach`처럼 꺾임이 없으면 통과합니다.

## 9. 좌표

- 원점과 축은 보드의 `origin`이 정합니다. 단위는 mm입니다.
- 소스에 적는 좌표, 길이, 반지름은 유한소수이므로 유리수입니다. 여기에 8절의 45도 배수 제한이 붙으면, 점과 진행 방향의 좌표는 모두 a + b√2 꼴(a와 b는 유리수)입니다. 이 꼴은 덧셈, 뺄셈, 곱셈, 나눗셈에 닫혀 있고, 같은지와 크기 순서를 오차 없이 판정할 수 있습니다.
    - 직선의 끝, 45도 배수 회전, 45도 배수 원호의 중심과 끝점과 다음 방향, `reach`의 꺾는 점이 모두 이 꼴 안에 머뭅니다.
    - 원호의 중간 점(45도 원호의 가운데 점에는 cos 22.5°가 들어감)과 두 점 사이의 일반 거리(예: √5)는 이 꼴 밖일 수 있습니다. 거리 요구는 두 값이 음수가 아니므로 제곱해서 비교합니다.
- 제조 좌표(정수 nm)로 바꾸는 반올림은 `toast compile`의 마지막 단계에서 한 번만 합니다. 정확히 0.5nm인 값은 0에서 먼 쪽으로 반올림합니다. 같은 정확 좌표는 늘 같은 정수가 되므로, 이어진 점은 제조 파일에서도 이어져 있습니다.
- 반대로 서로 다른 점이 반올림 뒤에 닿을 수는 있습니다. 그래서 반올림한 제조 도형에 10절의 연결 검사와 거리 검사를 한 번 더 돌립니다. 반올림 횟수는 늘지 않습니다.

## 10. 보드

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

- 배치는 절대 좌표(`at`)와 다른 부품 기준(`right_of ... by`) 두 가지입니다. 기준을 따라가면 끝내 절대 좌표에 닿아야 합니다. 자기 자신으로 돌아오면(A는 B 기준, B는 A 기준) 오류이고, 기준점의 좌표가 정해지지 않은 채 끝나도 오류입니다. 임의의 원점을 채워 넣지 않습니다.
- `connect`는 논리 연결입니다. 검사는 이렇게 합니다.
    - 포트를 모두 물리 핀까지 풉니다(6절).
    - 물리 핀 위에서 `connect`로 이은 묶음과, 층, 도금, via를 반영해 구리로 이어진 묶음을 각각 끝까지 따라가 연결 성분을 만듭니다.
    - 두 연결 성분이 같아야 합니다. `connect`로 묶었는데 구리로 이어지지 않은 핀도, 묶지 않았는데 구리로 이어진 핀(단락)도 오류입니다.
- 방향이 있는 핀의 넷에는 구동하는 핀(`out`)이 정확히 하나 있어야 합니다. 둘 이상이면 구동 충돌이고, 없으면 아무도 구동하지 않는 넷이라 둘 다 오류입니다. 연결 쌍마다가 아니라 넷마다 보므로, 출력 두 개가 입력 하나를 사이에 두고 만나는 경우도 잡습니다. `Power` 넷은 방향이 없어 이 검사에서 빠집니다.
- `between(A, B)`는 두 대상 사이의 거리 요구입니다. 그려진 도형이 지키는지 보는 검사입니다. A나 B가 고르는 대상이 하나도 없으면 경고합니다. 위 숫자는 형식을 보이려는 예시이며 규격 값이 아닙니다.
- `default line`은 배선 종류를 적지 않은 선에 쓰입니다.

## 11. 명령과 메시지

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

- 위 첫 실행은 한 보드에서 걸릴 수 있는 메시지를 모아 보인 것입니다. 각 줄은 이런 실수를 했을 때의 예입니다.
    - 두 번째 줄: `ThermocoupleFrontEnd`가 `port flip` 대신 `port Spi3V3 spi`를 썼을 때.
    - 세 번째 줄: 12V 코일 릴레이(동작 범위 9.0V to 15.6V로 가정)를 잘못 골랐을 때.
    - 네 번째 줄: 퓨즈를 12A로 잘못 골랐을 때(태그가 없어 줄 번호가 나옴).
    - 다섯 번째 줄: 와치독 출력에서 게이트 입력까지 배선을 그리지 않았을 때.
- 줄 번호는 10절의 `board ToastOven`, 6절의 `block ThermocoupleFrontEnd`와 `block SafeHeaterSwitch`를 각각 파일 하나로 두고 첫 줄부터 빈 줄을 포함해 센 값입니다. `board.tst:52`와 `:70`은 10절에서 생략한 배선 부분에 있는 줄입니다. 확장자 `.tst`는 임시입니다.
- `burned`는 실패이고, 어느 검사가 어느 대상에서 얼마로 걸렸는지 사실로 붙입니다. 1절의 즉시 중단 오류, 이름 오류, 10절의 연결 오류도 모두 실패입니다.
- 실행마다 최종 상태가 하나 나옵니다. 실패가 하나라도 있으면 `burned`이고, 돌지 못한 검사 수는 그 아래에 덧붙입니다. 실패는 없고 돌지 못한 검사만 있으면 `underbaked`입니다. 모든 검사가 돌았고 모두 통과하면 `well done`입니다. 경고는 최종 상태를 바꾸지 않습니다.
- 바깥 검사기(12절의 KiCad DRC)가 결과를 주지 못하면 그 검사는 돌지 못함으로 셉니다.
- `toast compile`은 `well done`일 때만 보드를 만듭니다. `burned`와 `underbaked`에서는 거부합니다.

## 12. 도구 구성

- OpenPE(Apache-2.0)를 포크하고, 포크 안에 Toast의 명령줄 진입점을 둡니다. OpenPE의 Project 모델과 검증기는 포크 안에 남깁니다.
- 정격·디레이팅 검사는 OpenPE DRC와 따로 도는 병렬 검사로 두고, 입력 형식을 공개해 KiCad 프로젝트와 Toast가 같은 입력을 만들게 합니다.
- OpenPE DRC는 연면거리를 검사하지 않습니다. 처음 몇 보드는 KiCad DRC(`creepage` 제약, KiCad 9.0부터)로 한 번 더 검사합니다.
- 첫 대상 보드는 토스터 오븐 리플로우 컨트롤러입니다.

## 13. 아직 정하지 않은 것

- 파일 확장자.
- CSS처럼 규칙 층(`@layer`)을 둘지. 보드 전체를 소스로 그리면서 여러 규칙 가운데 하나가 이기는 자리는 `default line`만 남았습니다.
- 선언의 집합을 내놓는 컴파일 시간 순수 함수(초기 안: `@fn StatusLed(...) -> block`)를 키워드 방식에서 어떤 모양으로 쓸지.
- 안전 논리 검사 `interlock`(릴레이 코일은 와치독이 정상이고 FAULT가 조용할 때만 켜진다)을 `func Check()` 안의 검사로 쓸지, 따로 둘지. 넷리스트에서 논리를 거꾸로 뽑아야 하는 검사라 모양보다 구현이 먼저 문제입니다.
- 넷 이름이 어디서 생기는지. 7절의 `net = gnd`와 메시지의 `MAINS`, `LV_5V`는 아직 정의되지 않은 이름입니다. `class lv`가 어떤 배선에 붙는지도 정하지 않았습니다.
- `Mains`, `HeaterOut` 인터페이스의 선 구성과, 값 없이 선언만 하는 속성(`load_current`)의 모양.
- 45도 배수가 아닌 각도의 지원(첫 구현 다음). 별도 수 표현, 부호 비교, 최종 반올림 규칙이 함께 필요합니다.
- 반올림한 원호가 원 위에 남는지. 중심이 원점이고 반지름이 1mm인 45도 원호의 정확한 끝점 (500000√2, 500000√2)nm는 (707107, 707107)로 반올림됩니다. 이 점과 중심 사이 거리의 제곱은 1,000,000,618,898nm²로, 반지름의 제곱 10¹²nm²보다 크고 거리로는 약 0.31nm 벗어납니다. 연결은 끊기지 않지만, 원호를 중심과 두 끝점으로 쓰는 출력 형식에서는 두 반지름이 달라집니다. 읽는 프로그램이 이 차이를 어떻게 다루는지는 확인하지 않았습니다. 출력 형식을 정할 때 원호를 반올림한 시작점, 중간점, 끝점으로 쓸지, 반올림한 끝점에 맞춰 중심을 다시 계산할지 함께 정합니다.
- 이긴 규칙과 진 규칙을 보여 주는 `toast explain` 명령을 둘지.
- 단위 목록과 단위 계산 규칙.
- 논리학과 집합론으로 쓰는 형식 정의.

## 14. 고치지 않고 남긴 것

| 반례 | 빈도 | 결과 | 판단 |
|---|---|---|---|
| `reach`가 도착 패드의 진입 방향을 맞추지 않음 | SMD 패드에서 흔함 | 연결은 되지만 패드 옆구리로 들어가는 모양 | `reach`가 방향까지 맞추게 하면 규칙이 늘고 `reach` 실패도 늘어나서 바꾸지 않음. 8절의 경고 하나만 둠 |

## 15. 부품 라이브러리에 맡긴 것

- 예시 코드의 부품 핀 이름(`SCK`, `SDI`, `SDO`, `CS`, `VDD`, `FAULT`, `COM`, `NO`, `COIL`, `CTRL` 등)과 모듈 포트 이름(`mcu.pwm`, `psu.dc`, `gate.y` 등)은 부품 라이브러리가 정할 이름입니다. 이 문서에서는 정의하지 않았고, 데이터시트와 대조하지 않았습니다.
- 예시의 정격, 동작 범위, 거리 값은 형식을 보이려는 값이며 규격이나 데이터시트에서 가져오지 않았습니다.
