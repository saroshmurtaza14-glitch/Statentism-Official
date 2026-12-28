# Statentism-Official
"""
A 20-operator discrete mathematical framework combining classical number theory,
statistics, and semiarithmetic (digit-structural operations).
"""

import math
import statistics


class Statentism:

    # --- TIER 1: DIGIT & REMAINDER OPERATORS ---

    @staticmethod
    def chamive(a: int, b: int) -> int:
        """
        Foundational Chamive Operator (a ا b).
        Concatenates digits of a and b (a || b) and returns remainder divided by (a + b).
        Output is known as a 'thim' (tau).
        Formula: thim = mod(a || b, a + b)
        """
        a, b = int(abs(a)), int(abs(b))
        if a + b == 0:
            return 0
        concat_val = int(f"{a}{b}")
        return concat_val % (a + b)

    @staticmethod
    def modulo(a: int, b: int) -> int:
        """Modulo Operator: mod(a, b)"""
        if b == 0:
            return 0
        return a % b

    # --- TIER 2: DIVISIBILITY & BOUNDS OPERATORS ---

    @staticmethod
    def gcf(a: int, b: int) -> int:
        """Greatest Common Factor / Divisor: GCF(a, b)"""
        return math.gcd(int(a), int(b))

    @staticmethod
    def lcm(a: int, b: int) -> int:
        """Least Common Multiple: LCM(a, b)"""
        return math.lcm(int(a), int(b))

    @staticmethod
    def minimum(a: float, b: float) -> float:
        """Minimum Operator: min(a, b)"""
        return min(a, b)

    @staticmethod
    def maximum(a: float, b: float) -> float:
        """Maximum Operator: max(a, b)"""
        return max(a, b)

    # --- TIER 3: GROWTH & SCALING OPERATORS ---

    @staticmethod
    def exponent(a: float, b: float) -> float:
        """Exponentiation Operator: a^b"""
        return a ** b

    @staticmethod
    def sqrt(x: float) -> float:
        """Square Root Operator: sqrt(x)"""
        if x < 0:
            raise ValueError("Square root undefined for negative numbers.")
        return math.sqrt(x)

    @staticmethod
    def factorial(n: int) -> int:
        """Factorial Operator: n!"""
        if n < 0:
            raise ValueError("Factorial undefined for negative integers.")
        return math.factorial(int(n))

    @staticmethod
    def logarithm(x: float, base: float = 10) -> float:
        """Logarithm Operator: log_base(x)"""
        if x <= 0:
            raise ValueError("Logarithm undefined for non-positive values.")
        return math.log(x, base)

    # --- TIER 4: WAVE & DISTRIBUTION OPERATORS ---

    @staticmethod
    def trig(x: float, func: str = 'sin') -> float:
        """Trigonometry Operator: sin, cos, tan"""
        func_map = {
            'sin': math.sin,
            'cos': math.cos,
            'tan': math.tan
        }
        if func not in func_map:
            raise ValueError(f"Unsupported trig function '{func}'. Use 'sin', 'cos', or 'tan'.")
        return func_map[func](x)

    @staticmethod
    def median(data: list) -> float:
        """Median Operator: median(S)"""
        return float(statistics.median(data))

    @staticmethod
    def mode(data: list) -> float:
        """Mode Operator: mode(S)"""
        try:
            return float(statistics.mode(data))
        except statistics.StatisticsError:
            return float(data[0])  # Fallback if no single mode

    # --- SECONDARY SUBCORE OPERATORS & EXTENDED MECHANICS ---

    @staticmethod
    def unit_chamive(a: int, b: int) -> int:
        """
        Unit Chamive Operator (a ء b).
        Evaluates multi-digit or unit-grouped operands using Arabic hamza syntax.
        Formula: mod(a || b, a + b)
        """
        return Statentism.chamive(a, b)

    @staticmethod
    def chamivections(a: int, b: int, max_steps: int = 100) -> int:
        """
        Iterative Chamivections (Chv(a, b)).
        Counts steps taken by applying chamive repeatedly until thim collapses to 0.
        """
        curr_a, curr_b = a, b
        steps = 0
        while steps < max_steps:
            t = Statentism.chamive(curr_a, curr_b)
            steps += 1
            if t == 0:
                break
            curr_a, curr_b = curr_b, t
        return steps

    @staticmethod
    def fregiordidge(a: float, b: float, c: float) -> float:
        """
        Fregiordidge Conditional Subtraction.
        Evaluates (b - c) strictly when a < b, otherwise returns b.
        """
        if a < b:
            return b - c
        return b

    @staticmethod
    def confregiordidge(a: float, b: float, c: float) -> tuple:
        """
        Confregiordidge Iterative Reduction.
        Repeatedly subtracts c from b (b - c*n) until value drops strictly below a.
        Returns tuple: (final_val, iterations_n)
        """
        if c <= 0:
            return b, 0
        n = 0
        curr = b
        while curr >= a:
            curr -= c
            n += 1
        return curr, n

    @staticmethod
    def ajakinate(state_val: int, threshold: float = 0.5) -> dict:
        """
        Jakine State Branching (Ajakinate pathway).
        Primary weighted state pathway evaluated on thim parity.
        """
        is_even = (state_val % 2 == 0)
        weight = 0.7 if is_even else 0.3
        active = weight >= threshold
        return {
            "pathway": "Ajakinate",
            "state_val": state_val,
            "weight": weight,
            "active": active
        }

    @staticmethod
    def cojakinate(state_val: int, threshold: float = 0.5) -> dict:
        """
        Jakine State Branching (Cojakinate pathway).
        Complementary weighted state pathway evaluated on thim parity.
        """
        is_even = (state_val % 2 == 0)
        weight = 0.3 if is_even else 0.7
        active = weight >= threshold
        return {
            "pathway": "Cojakinate",
            "state_val": state_val,
            "weight": weight,
            "active": active
        }

    # --- COMPOSITE & PRACTICAL FORMULAS ---

    @staticmethod
    def thim_hash(a: int, b: int) -> int:
        """
        ThimHash Checksum.
        Detects digit-transposition errors via factorials and thims.
        Formula: mod(LCM(a,b) + (a ا b)!, max(a,b))
        """
        thim = Statentism.chamive(a, b)
        lcm_val = Statentism.lcm(a, b)
        max_val = max(a, b)
        if max_val == 0:
            return 0
        fact_thim = math.factorial(thim)
        return (lcm_val + fact_thim) % max_val

    @staticmethod
    def stat_wave(x: int, k: int) -> float:
        """
        Statentist Wave Dampener (StatWave).
        Formula: sqrt( max(1, GCF(x,k) * |sin(x ا k)| * log10(x^k + 1)) )
        """
        thim = Statentism.chamive(x, k)
        gcf_val = Statentism.gcf(x, k)
        sin_val = abs(math.sin(thim))
        log_val = math.log10((x ** k) + 1)
        inner = max(1.0, gcf_val * sin_val * log_val)
        return math.sqrt(inner)

    @staticmethod
    def stat_piv(data: list) -> float:
        """
        Statentist Pivot (StatPiv).
        Formula: median(S) + (min(S) ا mode(S))
        """
        med = Statentism.median(data)
        min_val = int(min(data))
        mode_val = int(Statentism.mode(data))
        thim = Statentism.chamive(min_val, mode_val)
        return med + thim

    @staticmethod
    def thim_guard(identifier: int) -> dict:
        """
        ThimGuard ID and Receipt Verification.
        Splits identifier into two halves (a, b) and computes thim checksum.
        """
        s = str(abs(identifier))
        mid = len(s) // 2
        a = int(s[:mid]) if s[:mid] else 0
        b = int(s[mid:]) if s[mid:] else 0
        thim = Statentism.chamive(a, b)
        checksum = (a + b + thim) % 10
        return {
            "id": identifier,
            "part_a": a,
            "part_b": b,
            "thim": thim,
            "checksum": checksum,
            "valid": checksum == 0
        }

    # --- HETTA THEORY: 4-BASE QUANTUM GRAPHIC QUARTET ---

    @staticmethod
    def hetta(a: int, b: int) -> complex:
        """
        Hetta Function (Base A - Adenine).
        Primary terrain elevation and magnitude normal generator.
        """
        thim_ab = Statentism.chamive(a, b)
        lcm_val = Statentism.lcm(a, b)
        gcf_val = Statentism.gcf(a, b)
        num = math.sqrt(lcm_val + math.factorial(thim_ab))
        den = math.log10(gcf_val + (a ** 2) + (b ** 2) + 1)
        magnitude = num / den if den != 0 else num
        phase_deg = (a + b + thim_ab) % 360
        phase_rad = math.radians(phase_deg)
        return magnitude * complex(math.cos(phase_rad), math.sin(phase_rad)) * math.cos(min(a, b))

    @staticmethod
    def ahetta(a: int, b: int) -> complex:
        """
        Ahetta Function (Base T - Thymine).
        Mirrors Hetta with inverted chamive order (b ا a).
        """
        return Statentism.hetta(b, a)

    @staticmethod
    def cohetta(a: int, b: int) -> complex:
        """
        Cohetta Function (Base C - Cytosine).
        Couples Hetta with complex conjugate of Ahetta.
        """
        h = Statentism.hetta(a, b)
        ah_conj = Statentism.ahetta(a, b).conjugate()
        thim_ab = Statentism.chamive(a, b)
        thim_ba = Statentism.chamive(b, a)
        phase_shift = math.radians(thim_ab - thim_ba)
        return ((h + ah_conj) / 2.0) * complex(math.cos(-phase_shift), math.sin(-phase_shift))

    @staticmethod
    def dihetta(a: int, b: int) -> complex:
        """
        Dihetta Function (Base G - Guanine).
        Dual-Hetta tensor product projecting coordinates into 3D volume.
        """
        h1 = Statentism.hetta(a, b)
        thim_ab = Statentism.chamive(a, b)
        thim_ba = Statentism.chamive(b, a)
        h2 = Statentism.hetta(thim_ab, thim_ba)
        return h1 * h2

    # --- MASTER TEST SUITE / RUN ALL ---

    @classmethod
    def run_all(cls, a: int = 8, b: int = 9, data_sample: list = None) -> dict:
        """
        Executes all 20 operators and composite Statentist functions for given inputs,
        returning a formatted dictionary of calculated outputs.
        """
        if data_sample is None:
            data_sample = [12, 8, 9, 15, 8, 20]

        results = {
            "Inputs": {"a": a, "b": b, "data_sample": data_sample},
            "1. Chamive (a ا b)": cls.chamive(a, b),
            "2. Modulo (a mod b)": cls.modulo(a, b),
            "3. Exponentiation (a^b)": cls.exponent(a, b),
            "4. Square Root (sqrt(a))": cls.sqrt(a),
            "5. Factorial (a!)": cls.factorial(a),
            "6. Trigonometry (sin(a))": cls.trig(a, 'sin'),
            "7. Logarithm (log10(a))": cls.logarithm(a),
            "8. Minimum (min(a,b))": cls.minimum(a, b),
            "9. Maximum (max(a,b))": cls.maximum(a, b),
            "10. GCF (GCF(a,b))": cls.gcf(a, b),
            "11. LCM (LCM(a,b))": cls.lcm(a, b),
            "12. Median (median(S))": cls.median(data_sample),
            "13. Mode (mode(S))": cls.mode(data_sample),
            "14. Unit Chamive (a ء b)": cls.unit_chamive(a, b),
            "15. Chamivections (Chv(a,b))": cls.chamivections(a, b),
            "16. Fregiordidge (freg(a,b,3))": cls.fregiordidge(a, b, 3),
            "17. Confregiordidge (confreg(a,b,3))": cls.confregiordidge(a, b, 3),
            "18. Ajakinate State": cls.ajakinate(cls.chamive(a, b)),
            "19. Cojakinate State": cls.cojakinate(cls.chamive(a, b)),
            "20. Hetta Quartet (Het, Ahet, Cohet, Dihet)": {
                "Hetta (Adenine)": cls.hetta(a, b),
                "Ahetta (Thymine)": cls.ahetta(a, b),
                "Cohetta (Cytosine)": cls.cohetta(a, b),
                "Dihetta (Guanine)": cls.dihetta(a, b),
            },
            "Composite: ThimHash": cls.thim_hash(a, b),
            "Composite: StatWave": cls.stat_wave(a, b),
            "Composite: StatPiv": cls.stat_piv(data_sample),
            "Composite: ThimGuard": cls.thim_guard(89174),
        }
        return results


if __name__ == "__main__":
    # Ask the user for inputs, then print every operator's output.
    a = int(input("Enter a (whole number): "))
    b = int(input("Enter b (whole number): "))
    results = Statentism.run_all(a, b)
    for name, value in results.items():
        print(f"{name}: {value}")
