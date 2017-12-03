Get count of enum, given that the first case starts on 0 and there are no gaps in numbering.

`protocol CaseCountable {`
    `static var caseCount: Int { get }`
`}`

`extension CaseCountable where Self: RawRepresentable, Self.RawValue == Int {`
    `internal static var caseCount: Int {`
        `var count = 0`
        `while let _ = Self(rawValue: count) {`
            `count += 1`
        `}`
        `return count`
    `}`
`}`

Credit:
https://stackoverflow.com/a/33241181/2919327