# ============================================
# Dimensionale Quantenstring-Überlappungsanalyse
# Erweiterte Prohylan-Version
# ============================================

class Quantenstring {
    [double[]]$Position
    [System.Numerics.Complex]$Phase
    [double]$Energie

    Quantenstring(
        [double[]]$Position,
        [System.Numerics.Complex]$Phase,
        [double]$Energie)
    {
        $this.Position = $Position
        $this.Phase = $Phase
        $this.Energie = $Energie
    }
}

function Get-Distanz {
    param(
        [double[]]$A,
        [double[]]$B
    )

    if ($A.Count -ne $B.Count) {
        throw "Positionsvektoren besitzen unterschiedliche Dimensionen."
    }

    $sum = 0.0

    for ($i=0; $i -lt $A.Count; $i++) {
        $delta = $A[$i] - $B[$i]
        $sum += $delta * $delta
    }

    return [Math]::Sqrt($sum)
}

function Get-PhasenDifferenz {
    param(
        [System.Numerics.Complex]$P1,
        [System.Numerics.Complex]$P2
    )

    $winkel1 = [Math]::Atan2($P1.Imaginary,$P1.Real)
    $winkel2 = [Math]::Atan2($P2.Imaginary,$P2.Real)

    $diff = $winkel1 - $winkel2

    while ($diff -gt [Math]::PI) {
        $diff -= 2 * [Math]::PI
    }

    while ($diff -lt -[Math]::PI) {
        $diff += 2 * [Math]::PI
    }

    return [Math]::Abs($diff)
}

function Get-Ueberlappung {
    param(
        [Quantenstring]$A,
        [Quantenstring]$B
    )

    $dist = Get-Distanz $A.Position $B.Position

    $phaseDiff = Get-PhasenDifferenz $A.Phase $B.Phase

    $basis =
        [Math]::Exp(-$dist) *
        [Math]::Cos($phaseDiff)

    # Energiegewichtung
    $energieFaktor =
        1 / (1 + [Math]::Abs(
            $A.Energie - $B.Energie
        ))

    return $basis * $energieFaktor
}

function New-UeberlappungsMatrix {
    param(
        [Quantenstring[]]$Strings
    )

    $n = $Strings.Count

    $matrix = New-Object 'double[,]' $n,$n

    for ($i=0; $i -lt $n; $i++) {

        if ($Strings[$i].Position.Count -eq 0) {
            throw "Leerer Positionsvektor erkannt."
        }

        for ($j=$i; $j -lt $n; $j++) {

            $overlap =
                Get-Ueberlappung `
                    $Strings[$i] `
                    $Strings[$j]

            $matrix[$i,$j] = $overlap
            $matrix[$j,$i] = $overlap
        }
    }

    return $matrix
}

function Show-Matrix {
    param(
        [double[,]]$Matrix
    )

    $rows = $Matrix.GetLength(0)
    $cols = $Matrix.GetLength(1)

    Write-Host ""
    Write-Host "Überlappungsmatrix"
    Write-Host "==================="

    for ($i=0; $i -lt $rows; $i++) {

        $line = ""

        for ($j=0; $j -lt $cols; $j++) {
            $line += "{0:N4}`t" -f $Matrix[$i,$j]
        }

        Write-Host $line
    }
}

function Export-MatrixCsv {
    param(
        [double[,]]$Matrix,
        [string]$Datei = "ProhylanMatrix.csv"
    )

    $rows = $Matrix.GetLength(0)
    $cols = $Matrix.GetLength(1)

    $csv = @()

    for ($i=0; $i -lt $rows; $i++) {

        $row = @()

        for ($j=0; $j -lt $cols; $j++) {
            $row += $Matrix[$i,$j]
        }

        $csv += ($row -join ";")
    }

    $csv | Set-Content -Path $Datei -Encoding UTF8

    Write-Host ""
    Write-Host "CSV exportiert nach:"
    Write-Host $Datei
}

# ============================================
# Beispiel-Datensatz
# ============================================

Add-Type -AssemblyName System.Numerics

$Strings = @()

$Strings += [Quantenstring]::new(
    @(0,0,0),
    [System.Numerics.Complex]::new(1,0),
    10
)

$Strings += [Quantenstring]::new(
    @(1,2,1),
    [System.Numerics.Complex]::new(0.8,0.3),
    12
)

$Strings += [Quantenstring]::new(
    @(2,1,3),
    [System.Numerics.Complex]::new(0.2,0.9),
    17
)

$Strings += [Quantenstring]::new(
    @(5,4,2),
    [System.Numerics.Complex]::new(-0.5,0.7),
    32
)

# ============================================
# Berechnung
# ============================================

$Matrix = New-UeberlappungsMatrix $Strings

Show-Matrix $Matrix

Export-MatrixCsv `
    -Matrix $Matrix `
    -Datei "Prohylan_Ueberlappung.csv"

Write-Host ""
Write-Host "Analyse abgeschlossen."
