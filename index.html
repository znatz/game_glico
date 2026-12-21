<?php
declare(strict_types=1);

/**
 * 地雷グリコ (Landmine Glico) - ARCADE EDITION, PHP 8.0+
 * No third-party libraries (PHP built-ins + plain HTML/CSS/JS only;
 * sound/BGM are synthesized with the browser's Web Audio API).
 *
 * Start:  php -S localhost:8000 glico_game.php
 * Open:   http://localhost:8000/
 *
 * Rules (unchanged)
 *  - Race up GOAL steps against the CPU. Each side secretly sets
 *    MINES_PER_PLAYER mines; your mines only affect the CPU and vice versa.
 *  - Rock-paper-scissors each turn (draw = again). Winner climbs:
 *    Rock=グリコ 3, Scissors=チョコレイト 6, Paper=パイナツプル 6.
 *  - Landing on an enemy mine: it explodes and you go back MINE_PENALTY steps.
 *
 * Game layer added in this edition
 *  - Title screen, records (wins / best score / best combo) kept in localStorage.
 *  - 🔍 SCAN item: SCANS uses per game; probe a step to learn if the CPU mine is there.
 *  - COMBO (consecutive round wins), mine hits dealt/taken, final SCORE and RANK (S/A/B/C/D).
 *  - "Reach" warnings, CPU trash talk, particles, screen shake/flash, floating damage text,
 *    8-bit BGM, keyboard controls (1/2/3 or G/C/P to play, S to scan).
 *
 * Smart CPU (it never peeks at your hand, your hidden mines or your scans)
 *  - Mines: placed where you are most likely to land (multiples of 3), weighted-random, spread out.
 *  - Hands: predicts your next hand from your history, then picks by expected gain via softmax.
 */

const GOAL = 50;
const MINES_PER_PLAYER = 3;
const MINE_PENALTY = 10;
const SCANS = 2;
const HANDS = [
    1 => ['jp' => 'グー',   'word' => 'グリコ',       'steps' => 3, 'chars' => ['グ', 'リ', 'コ']],
    2 => ['jp' => 'チョキ', 'word' => 'チョコレイト', 'steps' => 6, 'chars' => ['チ', 'ヨ', 'コ', 'レ', 'イ', 'ト']],
    3 => ['jp' => 'パー',   'word' => 'パイナツプル', 'steps' => 6, 'chars' => ['パ', 'イ', 'ナ', 'ツ', 'プ', 'ル']],
];

session_start();

function beats(int $a, int $b): bool
{
    return (($a - $b + 3) % 3) === 2; // 1>2, 2>3, 3>1
}

/* ------------------------------------------------------------------ CPU AI */

/** P(a climber lands exactly on step s), assuming steps of 3 (1/3) or 6 (2/3). */
function landingProbabilities(): array
{
    $h = array_fill(0, GOAL + 1, 0.0);
    $h[0] = 1.0;
    for ($s = 1; $s <= GOAL; $s++) {
        $p = 0.0;
        if ($s >= 3) { $p += $h[$s - 3] / 3.0; }
        if ($s >= 6) { $p += $h[$s - 6] * 2.0 / 3.0; }
        $h[$s] = $p;
    }
    return $h;
}

function weightedPick(array $weights): int
{
    $total = array_sum($weights);
    if ($total <= 0) {
        return (int)array_rand($weights);
    }
    $r = random_int(0, 1000000) / 1000000 * $total;
    foreach ($weights as $k => $w) {
        $r -= $w;
        if ($r <= 0 && $w > 0) {
            return (int)$k;
        }
    }
    return (int)array_key_last($weights);
}

function cpuPickMines(string $ai): array
{
    $pool = range(1, GOAL - 1);
    if ($ai !== 'smart') {
        shuffle($pool);
        $mines = array_slice($pool, 0, MINES_PER_PLAYER);
        sort($mines);
        return $mines;
    }
    $h = landingProbabilities();
    $weights = [];
    for ($s = 1; $s <= GOAL - 1; $s++) {
        $weights[$s] = $h[$s] * $h[$s] + 0.0005; // non-multiples of 3 are rarely worth it
    }
    $mines = [];
    for ($n = 0; $n < MINES_PER_PLAYER; $n++) {
        $pick = weightedPick($weights);
        $mines[] = $pick;
        for ($d = -2; $d <= 2; $d++) { // spread: never two mines within 2 steps
            unset($weights[$pick + $d]);
        }
        if (count($weights) === 0) { break; }
    }
    while (count($mines) < MINES_PER_PLAYER) { // safety net
        $x = random_int(1, GOAL - 1);
        if (!in_array($x, $mines, true)) { $mines[] = $x; }
    }
    sort($mines);
    return $mines;
}

/** Estimated probability for each human hand next turn. */
function predictHuman(array $hist): array
{
    $p = [1 => 1.0, 2 => 1.0, 3 => 1.0];
    $n = count($hist);
    $w = 1.0;
    for ($i = $n - 1; $i >= 0; $i--) {          // recency-weighted frequency
        $p[$hist[$i]] += $w;
        $w *= 0.85;
    }
    if ($n >= 3) {                               // "after hand X you tend to play Y"
        $last = $hist[$n - 1];
        for ($i = 0; $i < $n - 1; $i++) {
            if ($hist[$i] === $last) {
                $p[$hist[$i + 1]] += 1.5;
            }
        }
    }
    $sum = array_sum($p);
    foreach ($p as $k => $v) { $p[$k] = $v / $sum; }
    return $p;
}

/** CPU's belief that landing on $s would hit one of YOUR hidden mines. */
function cpuRisk(array $g, int $s): float
{
    if ($s >= GOAL || in_array($s, $g['cpuSafe'], true)) {
        return 0.0;
    }
    $remaining = count($g['yourMines']);
    if ($remaining === 0) {
        return 0.0;
    }
    $total = 0.0;
    for ($i = 1; $i < GOAL; $i++) {
        if (!in_array($i, $g['cpuSafe'], true)) {
            $total += ($i % 3 === 0) ? 2.0 : 1.0;
        }
    }
    $w = ($s % 3 === 0) ? 2.0 : 1.0;
    return min(1.0, $remaining * $w / max($total, 0.0001));
}

function cpuChooseHand(array $g): int
{
    if (($g['ai'] ?? 'smart') !== 'smart') {
        return random_int(1, 3);
    }
    $p = predictHuman($g['hist']);
    $ev = [];
    foreach (HANDS as $h => $hd) {
        $e = 0.0;
        foreach (HANDS as $k => $kd) {
            if ($h === $k) { continue; }
            if (beats($h, $k)) {                  // CPU would climb
                $land = $g['cpu'] + $hd['steps'];
                $v = ($land >= GOAL) ? 60.0 : $hd['steps'] - MINE_PENALTY * cpuRisk($g, $land);
                $e += $p[$k] * $v;
            } else {                               // human would climb (CPU knows its own mines)
                $land = $g['you'] + $kd['steps'];
                $v = ($land >= GOAL) ? 60.0
                    : $kd['steps'] - (in_array($land, $g['cpuMines'], true) ? (float)MINE_PENALTY : 0.0);
                $e -= $p[$k] * $v;
            }
        }
        $ev[$h] = $e;
    }
    $max = max($ev);
    $weights = [];
    foreach ($ev as $h => $e) {
        $weights[$h] = exp(($e - $max) / 2.0);    // softmax, temperature 2
    }
    return weightedPick($weights);
}

/* ------------------------------------------------------------------- state */

/** Final score and rank (only meaningful once the game is over). */
function scoreOf(array $s): array
{
    $win = $s['winner'] === 'you';
    $parts = [
        'climb'  => $s['you'] * 10,
        'win'    => $win ? 1000 : 0,
        'hits'   => $s['hitsDealt'] * 300,
        'combo'  => $s['bestStreak'] * 50,
        'frugal' => $win ? $s['scans'] * 100 : 0,
        'hurt'   => -$s['hitsTaken'] * 100,
    ];
    $total = max(0, (int)array_sum($parts));
    if (!$win) {
        $rank = 'D';
    } elseif ($total >= 2400) {
        $rank = 'S';
    } elseif ($total >= 2000) {
        $rank = 'A';
    } elseif ($total >= 1700) {
        $rank = 'B';
    } else {
        $rank = 'C';
    }
    return ['score' => $total, 'parts' => $parts, 'rank' => $rank];
}

function publicState(array $events = [], array $round = []): array
{
    $s = $_SESSION['g'] ?? null;
    if ($s === null) {
        return ['phase' => 'setup', 'goal' => GOAL, 'minesPerPlayer' => MINES_PER_PLAYER,
                'penalty' => MINE_PENALTY, 'maxScans' => SCANS, 'events' => $events];
    }
    $over = $s['winner'] !== null;
    $scanMines = [];
    $scanSafe = [];
    foreach ($s['scanned'] as $step => $isMine) {
        if ($isMine) {
            if (in_array((int)$step, $s['cpuMines'], true)) { $scanMines[] = (int)$step; } // consumed mines drop out
        } else {
            $scanSafe[] = (int)$step;
        }
    }
    $out = [
        'phase' => $over ? 'over' : 'play',
        'goal' => GOAL,
        'minesPerPlayer' => MINES_PER_PLAYER,
        'penalty' => MINE_PENALTY,
        'maxScans' => SCANS,
        'ai' => $s['ai'],
        'you' => $s['you'],
        'cpu' => $s['cpu'],
        'yourMines' => $s['yourMines'],
        'cpuMinesLeft' => count($s['cpuMines']),
        'cpuMinesRevealed' => $over ? $s['cpuMines'] : [],
        'booms' => $s['booms'],
        'winner' => $s['winner'],
        'turn' => $s['turn'],
        'scans' => $s['scans'],
        'scanMines' => $scanMines,
        'scanSafe' => $scanSafe,
        'streak' => $s['streak'],
        'bestStreak' => $s['bestStreak'],
        'hitsDealt' => $s['hitsDealt'],
        'hitsTaken' => $s['hitsTaken'],
        'events' => $events,
        'round' => $round,
    ];
    if ($over) {
        $out['result'] = scoreOf($s);
    }
    return $out;
}

/** Move a runner. If it lands on an enemy mine the mine explodes and it falls back. */
function advance(int $pos, int $steps, array &$enemyMines, array &$booms): array
{
    $landed = $pos + $steps;
    if ($landed >= GOAL) {
        return ['pos' => GOAL, 'landed' => GOAL, 'boom' => false];
    }
    $i = array_search($landed, $enemyMines, true);
    if ($i === false) {
        return ['pos' => $landed, 'landed' => $landed, 'boom' => false];
    }
    array_splice($enemyMines, (int)$i, 1);
    $booms[] = $landed;
    $new = max(0, $landed - MINE_PENALTY);
    return ['pos' => $new, 'landed' => $landed, 'boom' => true];
}

if (isset($_GET['action'])) {
    header('Content-Type: application/json; charset=utf-8');
    $action = (string)$_GET['action'];
    $in = json_decode((string)file_get_contents('php://input'), true);
    $in = is_array($in) ? $in : [];

    if ($action === 'state') {
        echo json_encode(publicState());
    } elseif ($action === 'new') {
        $raw = $in['mines'] ?? [];
        $mines = [];
        if (is_array($raw)) {
            foreach ($raw as $m) {
                if (is_int($m) && $m >= 1 && $m <= GOAL - 1) {
                    $mines[$m] = $m;
                }
            }
        }
        if (count($mines) !== MINES_PER_PLAYER) {
            http_response_code(400);
            echo json_encode(['error' => 'pick_mines']);
            exit;
        }
        $ai = (($in['ai'] ?? 'smart') === 'random') ? 'random' : 'smart';
        $mine = array_values($mines);
        sort($mine);
        $_SESSION['g'] = [
            'you' => 0, 'cpu' => 0, 'yourMines' => $mine, 'cpuMines' => cpuPickMines($ai),
            'booms' => [], 'winner' => null, 'turn' => 1,
            'ai' => $ai, 'hist' => [], 'cpuSafe' => [],
            'scans' => SCANS, 'scanned' => [],
            'streak' => 0, 'bestStreak' => 0, 'hitsDealt' => 0, 'hitsTaken' => 0,
        ];
        echo json_encode(publicState([['t' => 'start']]));
    } elseif ($action === 'reset') {
        unset($_SESSION['g']);
        echo json_encode(publicState());
    } elseif ($action === 'scan') {
        $g = $_SESSION['g'] ?? null;
        $step = $in['step'] ?? null;
        if ($g === null || $g['winner'] !== null || !is_int($step) || $step < 1 || $step > GOAL - 1
            || $g['scans'] <= 0 || isset($g['scanned'][$step])) {
            http_response_code(400);
            echo json_encode(['error' => 'invalid_move']);
            exit;
        }
        $isMine = in_array($step, $g['cpuMines'], true);
        $g['scans']--;
        $g['scanned'][$step] = $isMine;
        $_SESSION['g'] = $g;
        echo json_encode(publicState([['t' => 'scan', 'step' => $step, 'mine' => $isMine]]));
    } elseif ($action === 'play') {
        $g = $_SESSION['g'] ?? null;
        $hand = $in['hand'] ?? null;
        if ($g === null || $g['winner'] !== null || !in_array($hand, [1, 2, 3], true)) {
            http_response_code(400);
            echo json_encode(['error' => 'invalid_move']);
            exit;
        }
        $theirs = cpuChooseHand($g);          // decided BEFORE looking at $hand
        $g['hist'][] = $hand;
        $g['hist'] = array_slice($g['hist'], -40);

        $round = ['you' => $hand, 'cpu' => $theirs, 'youJp' => HANDS[$hand]['jp'],
                  'cpuJp' => HANDS[$theirs]['jp'], 'result' => 'draw', 'moves' => []];
        $events = [];
        if ($hand === $theirs) {
            $events[] = ['t' => 'draw'];
        } elseif (beats($hand, $theirs)) {
            $h = HANDS[$hand];
            $round['result'] = 'win';
            $events[] = ['t' => 'win', 'who' => 'you', 'word' => $h['word'], 'steps' => $h['steps']];
            $from = $g['you'];
            $r = advance($from, $h['steps'], $g['cpuMines'], $g['booms']);
            $g['you'] = $r['pos'];
            $g['streak']++;
            $g['bestStreak'] = max($g['bestStreak'], $g['streak']);
            if ($r['boom']) {
                $g['hitsDealt']++;
                $events[] = ['t' => 'boom', 'who' => 'you', 'landed' => $r['landed'], 'final' => $r['pos']];
            }
            $round['moves'][] = ['who' => 'you', 'from' => $from, 'steps' => $h['steps'], 'landed' => $r['landed'],
                                 'boom' => $r['boom'], 'final' => $r['pos'], 'chars' => $h['chars'], 'word' => $h['word']];
            $g['turn']++;
        } else {
            $h = HANDS[$theirs];
            $round['result'] = 'lose';
            $events[] = ['t' => 'win', 'who' => 'cpu', 'word' => $h['word'], 'steps' => $h['steps']];
            $from = $g['cpu'];
            $r = advance($from, $h['steps'], $g['yourMines'], $g['booms']);
            $g['cpu'] = $r['pos'];
            $g['streak'] = 0;
            if ($r['boom']) {
                $g['hitsTaken']++;
                $events[] = ['t' => 'boom', 'who' => 'cpu', 'landed' => $r['landed'], 'final' => $r['pos']];
                $g['cpuSafe'][] = $r['landed'];       // mine consumed -> step is now known safe
            } elseif ($r['pos'] < GOAL) {
                $g['cpuSafe'][] = $r['pos'];          // landed fine -> known safe
            }
            $round['moves'][] = ['who' => 'cpu', 'from' => $from, 'steps' => $h['steps'], 'landed' => $r['landed'],
                                 'boom' => $r['boom'], 'final' => $r['pos'], 'chars' => $h['chars'], 'word' => $h['word']];
            $g['turn']++;
        }
        if ($g['you'] >= GOAL) {
            $g['winner'] = 'you';
            $events[] = ['t' => 'end', 'winner' => 'you'];
        } elseif ($g['cpu'] >= GOAL) {
            $g['winner'] = 'cpu';
            $events[] = ['t' => 'end', 'winner' => 'cpu'];
        }
        $_SESSION['g'] = $g;
        echo json_encode(publicState($events, $round));
    } else {
        http_response_code(404);
        echo json_encode(['error' => 'unknown']);
    }
    exit;
}
?><!doctype html>
<html lang="ja">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>地雷グリコ</title>
<style>
  :root {
    --bg: #090d1b; --ink: #f4f6ff; --card: #141b30; --line: #2b3858;
    --you: #ff4f78; --cpu: #4ca8ff; --mine: #ffc857; --boom: #ff5a45; --ok: #43e0a0; --muted: #9eaccb;
  }
  * { box-sizing: border-box; }
  body { margin: 0; min-height: 100vh; color: var(--ink);
         font-family: "Hiragino Sans", "Yu Gothic", system-ui, sans-serif;
         background: radial-gradient(ellipse at 50% -15%, rgba(65,91,180,.34), transparent 48%),
                     radial-gradient(circle at 8% 70%, rgba(255,79,120,.08), transparent 28%), #090d1b;
         background-attachment: fixed; overflow-x: hidden; }
  main { max-width: 980px; margin: 0 auto; padding: 24px 18px 40px; }
  header { display: flex; justify-content: space-between; align-items: center; gap: 10px; margin-bottom: 18px; }
  h1 { margin: 0 0 4px; font-size: clamp(2rem, 5vw, 3rem); font-weight: 950; letter-spacing: .12em;
       line-height: 1.05; color: #fff; text-shadow: 0 0 22px rgba(92,151,255,.34); }
  .sub { margin: 8px 0 0; color: #aab8d8; font-size: .9rem; line-height: 1.65; }
  .card { position: relative; overflow: hidden; padding: 18px; margin-bottom: 16px; border-radius: 18px;
          background: linear-gradient(145deg, rgba(25,35,61,.97), rgba(16,23,42,.97)); border: 1px solid #344365;
          box-shadow: 0 12px 32px rgba(0,0,0,.22), inset 0 1px 0 rgba(255,255,255,.035); }
  .card::before { content: ""; position: absolute; left: 18px; right: 18px; top: 0; height: 1px;
                  background: linear-gradient(90deg, transparent, rgba(129,170,255,.55), transparent); }
  .status { display: flex; gap: 12px; flex-wrap: wrap; align-items: center; justify-content: space-between; font-size: 1.05rem; }
  .status b { display: inline-block; min-width: 2ch; margin-left: 5px; font-size: 1.45rem; font-variant-numeric: tabular-nums; }
  .pill { padding: 5px 12px; border-radius: 7px; font-weight: 800; color: #fff; font-size: .76rem; letter-spacing: .12em; }
  .pill.you { background: linear-gradient(135deg,#ff527b,#d82e62); }
  .pill.cpu { background: linear-gradient(135deg,#4eafff,#2866d8); }
  .muted, .legend { color: var(--muted); font-size: .9rem; }
  .race-progress { display: grid; gap: 8px; margin-top: 15px; }
  .progress-row { display: grid; grid-template-columns: 38px 1fr; gap: 10px; align-items: center; }
  .progress-label { font-size: .68rem; font-weight: 900; letter-spacing: .12em; color: #aab8d8; }
  .progress-track { height: 9px; overflow: hidden; border-radius: 99px; background: #080d19; border: 1px solid #34415e; }
  .progress-fill { width: 0; height: 100%; border-radius: inherit; transition: width .18s ease-out; }
  .you-fill { background: linear-gradient(90deg,#ff8a9f,#ff3e73); box-shadow: 0 0 12px #ff4f78; }
  .cpu-fill { background: linear-gradient(90deg,#83d2ff,#398bff); box-shadow: 0 0 12px #4ca8ff; }
  .reach-glow .progress-track { animation: glow .8s infinite alternate; }

  #board { display: grid; grid-template-columns: repeat(10, 1fr); gap: 6px; padding: 4px; }
  .cell { position: relative; aspect-ratio: 1 / 1; min-width: 0; overflow: hidden; user-select: none;
          border: 1px solid #354363; border-radius: 10px; color: #e5ebff; padding: 2px 4px;
          background: linear-gradient(145deg,#202c49,#141d34);
          box-shadow: inset 0 1px 0 rgba(255,255,255,.045), 0 3px 7px rgba(0,0,0,.2);
          font-size: clamp(.58rem, 1.5vw, .78rem); transition: transform .15s, border-color .15s, box-shadow .15s; }
  .cell .n { color: #8798bd; font-weight: 700; }
  .cell.start { background: linear-gradient(145deg,#253b5d,#172944); border-color: #5d83ba; }
  .cell.goal { color: #fff; background: linear-gradient(145deg,#17684e,#123e3b); border-color: #43e0a0;
               box-shadow: 0 0 16px rgba(67,224,160,.17), inset 0 0 12px rgba(67,224,160,.08); }
  .cell.goal .n { color: #aaffd7; }
  .cell.setup { cursor: crosshair; }
  .cell.m3 { background: linear-gradient(145deg,#273b59,#1c2d47); }
  .cell.setup:hover { transform: translateY(-3px); border-color: var(--mine); box-shadow: 0 0 14px rgba(255,200,87,.28); }
  .cell.scannable { cursor: crosshair; animation: scanpulse 1s infinite alternate; }
  .cell.scannable:hover { transform: scale(1.08); border-color: #7be3ff; }
  .cell.mymine { background: linear-gradient(145deg,#554222,#302719); border-color: #d79c37; box-shadow: inset 0 0 12px rgba(255,200,87,.12); }
  .cell.boom { background: linear-gradient(145deg,#6b292e,#351c2a); border-color: #ff6558; }
  .cell.revealed { background: linear-gradient(145deg,#49366d,#292343); border-color: #a887ff; }
  .cell.found { background: linear-gradient(145deg,#6a2a45,#3a1b33); border-color: #ff79b0; box-shadow: 0 0 12px rgba(255,121,176,.35); }
  .cell.clear { background: linear-gradient(145deg,#1d4a45,#16322f); border-color: #2fa88a; }
  .cell.explode { animation: flash .6s ease-out; z-index: 2; }
  .tok { position: absolute; bottom: 3px; left: 0; right: 0; text-align: center; font-weight: 800;
         font-size: clamp(.75rem, 2vw, 1.1rem); line-height: 1; text-shadow: 0 2px 5px #000; }
  .tok span { display: inline-block; }
  .tok .p { color: #ff7897; } .tok .c { color: #76c4ff; }
  .tok .hop { animation: hop .17s ease-out; }
  .icon { position: absolute; top: 1px; right: 3px; font-size: .9rem; filter: drop-shadow(0 2px 3px #000); }
  .cell.explode .icon { animation: pop .6s ease-out; }
  .shake { animation: shake .45s; }
  .legend { display: flex; gap: 12px 18px; flex-wrap: wrap; font-size: .8rem; padding: 8px 2px 0; }

  button { font: inherit; cursor: pointer; color: #edf2ff; font-weight: 700; border: 1px solid #536487;
           border-radius: 11px; padding: 11px 17px; background: linear-gradient(180deg,#263553,#1b2741);
           box-shadow: 0 4px 0 #0b1222, 0 7px 15px rgba(0,0,0,.2);
           transition: transform .12s, filter .12s, box-shadow .12s, border-color .12s; }
  button:hover:not(:disabled) { color: #fff; background: linear-gradient(180deg,#35496f,#263858); border-color: #8ca8dc;
                                transform: translateY(-2px); box-shadow: 0 6px 0 #0b1222, 0 10px 20px rgba(0,0,0,.26); }
  button:active:not(:disabled) { transform: translateY(2px); box-shadow: 0 1px 0 #0b1222; }
  button:disabled { opacity: .38; cursor: not-allowed; filter: grayscale(.45); }
  .primary { color: #fff; border-color: #ff527b; background: linear-gradient(135deg,#ff6688,#d92f62);
             box-shadow: 0 4px 0 #7d2342, 0 8px 20px rgba(255,63,111,.2); }
  .primary:hover:not(:disabled) { background: linear-gradient(135deg,#ff829c,#eb3c70); }
  .item.active { border-color: #7be3ff; box-shadow: 0 0 0 2px rgba(123,227,255,.45), 0 4px 0 #0b1222; background: linear-gradient(180deg,#2a5c78,#1d4157); }
  #muteBtn, #langBtn { padding: 6px 10px; font-size: 1.2rem; background: #1b2741; }
  #langBtn { font-size: .95rem; }
  .tools { display: flex; gap: 6px; }
  .hands { display: flex; gap: 10px; flex-wrap: wrap; }
  .hand { flex: 1 1 150px; min-height: 86px; font-size: 1.08rem; border-color: #50648d;
          background: linear-gradient(145deg,#293958,#1a2743); position: relative; }
  .hand small { display: block; margin-top: 6px; color: #aebcda; font-size: .78rem; font-weight: 400; }
  .hand kbd { position: absolute; top: 6px; right: 8px; font: 700 .7rem monospace; color: #8ea2cf;
              border: 1px solid #4a5b82; border-radius: 4px; padding: 0 5px; }
  .hand[data-hand="1"] { border-bottom: 3px solid #ff6688; }
  .hand[data-hand="2"] { border-bottom: 3px solid #70baff; }
  .hand[data-hand="3"] { border-bottom: 3px solid #70dfb0; }
  .opts { margin: 8px 0; display: flex; gap: 10px 20px; flex-wrap: wrap; color: #dbe4ff; }
  .opts label { cursor: pointer; }
  input[type="radio"] { accent-color: #ff527b; }
  #setupPanel > b { display: block; font-size: 1.15rem; letter-spacing: .04em; }
  #setupPanel p { line-height: 1.7; }

  #reach { min-height: 1.6em; text-align: center; font-weight: 800; letter-spacing: .04em; }
  #reach.you { color: #ff9ab0; animation: blink .8s infinite alternate; }
  #reach.cpu { color: #8fcaff; animation: blink .8s infinite alternate; }
  #versus { display: flex; justify-content: center; gap: clamp(8px,3vw,24px); align-items: center;
            font-size: clamp(1rem,3vw,1.45rem); font-weight: 800; min-height: 2.7em; text-shadow: 0 2px 10px rgba(0,0,0,.3); }
  #versus .res { font-size: .76rem; letter-spacing: .1em; padding: 6px 12px; border-radius: 99px; color: #fff;
                 border: 1px solid rgba(255,255,255,.15); background: #58627b; }
  #versus .res.win { background: #167c5c; } #versus .res.lose { background: #a53245; }
  .fist { display: inline-block; font-size: 2rem; animation: fist .26s ease-in-out infinite alternate; }
  .fist.r { transform: scaleX(-1); animation-name: fistr; }
  #call { display: flex; justify-content: center; align-items: baseline; gap: 4px; min-height: 3em; margin: 4px 0 8px; font-weight: 800; }
  #call .who { font-size: .85rem; margin-right: 8px; padding: 4px 10px; border-radius: 99px; color: #fff; background: #465575; }
  #call.you .who { background: var(--you); } #call.cpu .who { background: var(--cpu); }
  #call .ch { font-size: clamp(1.35rem,4vw,2rem); font-weight: 900; color: #f4f6ff; opacity: .18; transition: opacity .1s, transform .1s; }
  #call .ch.on { opacity: 1; transform: scale(1.15); }
  #call.you .ch.on { color: #ff7897; text-shadow: 0 0 14px rgba(255,79,120,.45); }
  #call.cpu .ch.on { color: #76c4ff; text-shadow: 0 0 14px rgba(76,168,255,.45); }
  #cpuSay { min-height: 1.9em; margin: 2px 0 6px; color: #9fd0ff; font-style: italic; }
  #log { white-space: pre-line; min-height: 3.2em; margin: 8px 0 14px; padding: 11px 13px; font-weight: 600; line-height: 1.65;
         border-left: 3px solid #7188b8; border-radius: 0 9px 9px 0; color: #dce5ff; background: rgba(5,10,22,.36); }
  .row { display: flex; gap: 10px; flex-wrap: wrap; align-items: center; margin-bottom: 12px; }
  .chip { padding: 4px 10px; border-radius: 99px; background: #0d1426; border: 1px solid #34415e; font-size: .8rem; font-weight: 700; }
  #comboChip.hot { color: #ffd166; border-color: #ffd166; box-shadow: 0 0 10px rgba(255,209,102,.35); }

  #overPanel { text-align: center; padding: 26px 18px; }
  #overMsg { font-size: clamp(1.5rem,5vw,2.25rem); font-weight: 800; letter-spacing: .04em; margin-bottom: 6px; }
  #rankBig { font-size: 5.5rem; font-weight: 950; line-height: 1; margin: 6px 0; animation: stamp .6s cubic-bezier(.2,1.6,.4,1) both; }
  .rank-S { color: #ffd166; text-shadow: 0 0 30px rgba(255,209,102,.7); } .rank-A { color: #ff7897; text-shadow: 0 0 24px rgba(255,79,120,.5); }
  .rank-B { color: #76c4ff; } .rank-C { color: #8be0b0; } .rank-D { color: #8b93a8; }
  #scoreTable { margin: 8px auto 14px; border-collapse: collapse; min-width: min(360px, 90%); text-align: left; }
  #scoreTable td { padding: 3px 10px; border-bottom: 1px dashed #34415e; }
  #scoreTable td:last-child { text-align: right; font-variant-numeric: tabular-nums; }
  #scoreTable tr.total td { font-weight: 900; font-size: 1.15rem; border-bottom: 0; color: #ffd166; }
  #err { margin: 8px 4px; color: var(--boom); font-weight: 700; }
  .hidden { display: none !important; }

  #title { position: fixed; inset: 0; z-index: 50; display: flex; flex-direction: column; align-items: center; justify-content: center;
           gap: 14px; padding: 20px; text-align: center; background: radial-gradient(circle at 50% 40%, #1b2850, #070a15 70%); }
  #title h2 { margin: 0; font-size: clamp(2.6rem, 11vw, 5.5rem); font-weight: 950; letter-spacing: .14em; color: #fff;
              text-shadow: 0 0 30px rgba(92,151,255,.6), 0 4px 0 #2b3a78; }
  #title .tag { color: #ffc857; letter-spacing: .3em; font-weight: 800; }
  #title .how { max-width: 520px; color: #b8c5e6; line-height: 1.8; font-size: .92rem; }
  #startGame { font-size: 1.4rem; padding: 16px 44px; letter-spacing: .15em; animation: blink 1s infinite alternate; }
  #records { color: #9eaccb; font-size: .85rem; }

  #fx { position: fixed; inset: 0; width: 100%; height: 100%; pointer-events: none; z-index: 60; }
  #flash { position: fixed; inset: 0; pointer-events: none; z-index: 55; opacity: 0; }
  #flash.go { animation: screenflash .5s ease-out; }
  #banner { position: fixed; left: 0; right: 0; top: 36%; text-align: center; pointer-events: none; z-index: 62;
            font-size: clamp(2rem, 9vw, 4.5rem); font-weight: 950; letter-spacing: .08em; opacity: 0;
            -webkit-text-stroke: 2px rgba(0,0,0,.45); text-shadow: 0 0 26px currentColor; }
  #banner.go { animation: banner 1.1s ease-out; }
  .float { position: fixed; z-index: 61; pointer-events: none; font-weight: 950; font-size: 1.5rem; white-space: nowrap;
           transform: translate(-50%, 0); animation: floatup 1.1s ease-out forwards; text-shadow: 0 2px 6px #000; }

  @keyframes hop { 0% { transform: translateY(0); } 40% { transform: translateY(-9px) scale(1.35); } 100% { transform: translateY(0); } }
  @keyframes flash { 0% { background: #fff; box-shadow: 0 0 0 0 rgba(255,120,0,.9); transform: scale(1); }
                     35% { background: #ffb347; box-shadow: 0 0 22px 10px rgba(255,120,0,.7); transform: scale(1.25); }
                     100% { box-shadow: 0 0 0 0 rgba(255,120,0,0); transform: scale(1); } }
  @keyframes pop { 0% { transform: scale(.2); } 40% { transform: scale(2.2); } 100% { transform: scale(1); } }
  @keyframes shake { 0%,100% { transform: translate(0); } 20% { transform: translate(-6px,3px); }
                     40% { transform: translate(6px,-3px); } 60% { transform: translate(-5px,-3px); } 80% { transform: translate(4px,3px); } }
  @keyframes blink { from { opacity: 1; } to { opacity: .55; } }
  @keyframes glow { from { box-shadow: 0 0 0 rgba(255,209,102,0); } to { box-shadow: 0 0 14px rgba(255,209,102,.9); } }
  @keyframes scanpulse { from { box-shadow: 0 0 0 rgba(123,227,255,0); } to { box-shadow: 0 0 10px rgba(123,227,255,.7); } }
  @keyframes fist { from { transform: translateY(-8px) rotate(-12deg); } to { transform: translateY(8px) rotate(12deg); } }
  @keyframes fistr { from { transform: scaleX(-1) translateY(-8px) rotate(-12deg); } to { transform: scaleX(-1) translateY(8px) rotate(12deg); } }
  @keyframes stamp { from { transform: scale(4); opacity: 0; } to { transform: scale(1); opacity: 1; } }
  @keyframes screenflash { 0% { opacity: .85; } 100% { opacity: 0; } }
  @keyframes banner { 0% { opacity: 0; transform: scale(.4); } 20% { opacity: 1; transform: scale(1.1); }
                      70% { opacity: 1; transform: scale(1); } 100% { opacity: 0; transform: scale(1.15); } }
  @keyframes floatup { 0% { opacity: 0; transform: translate(-50%, 0) scale(.6); } 15% { opacity: 1; transform: translate(-50%, -10px) scale(1.2); }
                       100% { opacity: 0; transform: translate(-50%, -64px) scale(1); } }

  @media (max-width: 560px) {
    main { padding: 16px 10px 28px; }
    .card { padding: 13px; border-radius: 14px; }
    #board { gap: 3px; padding: 0; }
    .cell { border-radius: 6px; padding: 1px 2px; }
    .legend { font-size: .72rem; gap: 8px 12px; }
    .status { gap: 8px; } .status b { font-size: 1.2rem; }
    #turnInfo { width: 100%; order: 3; }
    #langBtn { font-size: .82rem; }
  }
  @media (prefers-reduced-motion: reduce) {
    *, *::before, *::after { animation: none !important; transition-duration: .01ms !important; scroll-behavior: auto !important; }
  }
</style>
</head>
<body>

<div id="title">
  <div class="tag">ARCADE EDITION</div>
  <h2>地雷グリコ</h2>
  <p class="how" data-i18n="how"></p>
  <button class="primary" id="startGame" data-i18n="pressStart"></button>
  <div id="records"></div>
</div>

<canvas id="fx"></canvas>
<div id="flash"></div>
<div id="banner"></div>

<main>
  <header>
    <div>
      <h1>地雷グリコ</h1>
      <p class="sub" data-i18n="sub"></p>
    </div>
    <div class="tools">
      <button id="langBtn" data-i18n="langBtn"></button>
      <button id="muteBtn">🔊</button>
    </div>
  </header>

  <div class="card" id="statusCard">
    <div class="status">
      <span><span class="pill you" data-i18n="you"></span> <b id="youPos">0</b></span>
      <span class="muted" id="turnInfo"></span>
      <span><span class="pill cpu" data-i18n="cpu"></span> <b id="cpuPos">0</b></span>
    </div>
    <div class="race-progress">
      <div class="progress-row" id="youRow"><span class="progress-label">YOU</span><div class="progress-track"><div id="youProgress" class="progress-fill you-fill"></div></div></div>
      <div class="progress-row" id="cpuRow"><span class="progress-label">CPU</span><div class="progress-track"><div id="cpuProgress" class="progress-fill cpu-fill"></div></div></div>
    </div>
  </div>

  <div class="card">
    <div id="board"></div>
    <div class="legend">
      <span data-i18n="legP"></span>
      <span data-i18n="legC"></span>
      <span data-i18n="legMine"></span>
      <span data-i18n="legBoom"></span>
      <span data-i18n="legRev"></span>
      <span data-i18n="legScan"></span>
    </div>
  </div>

  <div class="card" id="setupPanel">
    <b data-i18n="setupTitle"></b>
    <p class="muted" data-i18n="setupHelp"></p>
    <div class="opts">
      <label><input type="radio" name="ai" value="smart" checked> <span data-i18n="aiSmart"></span></label>
      <label><input type="radio" name="ai" value="random"> <span data-i18n="aiRandom"></span></label>
    </div>
    <button class="primary" id="startBtn" data-i18n="start" disabled></button>
    <button id="randBtn" data-i18n="rand"></button>
    <button id="clearBtn" data-i18n="clear"></button>
    <span id="setupCount" class="muted"></span>
  </div>

  <div class="card hidden" id="playPanel">
    <div class="row">
      <span class="chip" id="comboChip"></span>
      <span class="chip" id="hitChip"></span>
      <button class="item" id="scanBtn"></button>
    </div>
    <div id="reach"></div>
    <div id="versus"><span>&nbsp;</span></div>
    <div id="call"></div>
    <div id="cpuSay"></div>
    <div id="log"></div>
    <div class="hands">
      <button class="hand" data-hand="1"><kbd>1 / G</kbd><span data-i18n="hand1"></span></button>
      <button class="hand" data-hand="2"><kbd>2 / C</kbd><span data-i18n="hand2"></span></button>
      <button class="hand" data-hand="3"><kbd>3 / P</kbd><span data-i18n="hand3"></span></button>
    </div>
  </div>

  <div class="card hidden" id="overPanel">
    <div id="overMsg"></div>
    <div id="rankBig"></div>
    <table id="scoreTable"></table>
    <div class="muted" id="overRecord" style="margin-bottom:12px"></div>
    <button class="primary" id="againBtn" data-i18n="again"></button>
  </div>

  <div id="err"></div>
</main>

<script>
(() => {
  'use strict';
  const $ = (id) => document.getElementById(id);
  const HAND_ICON = {1: '✊', 2: '✌️', 3: '✋'};
  const REDUCED = !!(window.matchMedia && matchMedia('(prefers-reduced-motion: reduce)').matches);
  const SLOW = REDUCED ? 0.3 : 1;
  const sleep = (ms) => new Promise((r) => setTimeout(r, ms * SLOW));

  let st = null;            // last state from the server
  let view = null;          // what the board currently shows (may lag behind st during animation)
  let picks = new Set();
  let busy = false;
  let scanMode = false;
  let started = false;      // title screen dismissed

  /* -------------------------------------------------------------------- i18n */
  const I18N = {
    en: {
      sub: 'Rock = グリコ 3 steps · Scissors = チョコレイト 6 · Paper = パイナツプル 6 · Enemy mine = back {pen} steps',
      you: 'YOU', cpu: 'CPU', langBtn: '日本語', mute: 'Toggle sound',
      pressStart: 'PRESS START',
      how: 'Race to step 50 with rock-paper-scissors. Hide 3 mines for the CPU, dodge its mines, build COMBOS, use 🔍 SCAN to read its mind… and chase an S rank.',
      legP: '<b style="color:var(--you)">P</b> you', legC: '<b style="color:var(--cpu)">C</b> CPU',
      legMine: '💣 your mine', legBoom: '💥 exploded', legRev: '🟣 CPU mine (shown at end)',
      legScan: '🎯 scanned mine · ✓ scanned safe',
      setupTitle: 'Set your mines',
      setupHelp: 'Click {mpp} steps on the board above (1–49). Your mines only hurt the CPU; the CPU hides its own mines too.<br>'
        + 'Hint: everyone climbs 3 or 6 at a time, so the likely landing spots are multiples of 3 (shaded) — until someone gets blown back {pen} steps.',
      aiSmart: 'Smart CPU', aiRandom: 'Random CPU', start: 'Start game', clear: 'Clear', rand: '🎲 Random',
      hand1: '✊ グー<small>グリコ · 3 steps</small>',
      hand2: '✌️ チョキ<small>チョコレイト · 6 steps</small>',
      hand3: '✋ パー<small>パイナツプル · 6 steps</small>',
      again: 'Play again',
      res_win: 'WIN', res_lose: 'LOSE', res_draw: 'DRAW',
      placeMines: 'Place your mines', gameOver: 'Game over',
      turnInfo: 'Turn {turn} · CPU mines left: {cm} · yours: {ym} · CPU: {ai}',
      ai_smart: 'Smart', ai_random: 'Random',
      selected: '{n} / {m} selected',
      scanBtn: '🔍 Scan ({n}) [S]', scanOn: '🔍 Pick a step… [S]',
      combo: '🔥 Combo ×{n}', hits: '💥 Hits {d} · Taken {k}',
      reachYou: '🔥 One win from the top!', reachCpu: '⚠️ CPU is one win from the top!',
      bigWin: '🎉 YOU WIN!', bigLose: '😢 CPU wins...',
      ev_start: 'Game start! Choose your hand.', ev_draw: 'Draw! Go again.',
      ev_win_you: 'You win! {word}! +{steps} steps.', ev_win_cpu: 'CPU wins! {word}! +{steps} steps.',
      ev_boom: '💥 BOOM! {who} stepped on a mine at {landed} and fell back to {final}!',
      ev_scan_hit: '🔍 Scan: a CPU mine is hiding at step {step}!', ev_scan_safe: '🔍 Scan: step {step} is clear.',
      who_you: 'You', who_cpu: 'CPU',
      ev_end_you: '🎉 You reached the top! YOU WIN!', ev_end_cpu: '😢 The CPU reached the top first...',
      bn_combo: 'COMBO ×{n}!', bn_boomYou: 'MINE HIT!', bn_boomCpu: 'DIRECT HIT!', bn_win: 'VICTORY!', bn_lose: 'DEFEAT...',
      sc_climb: 'Height reached', sc_win: 'Victory bonus', sc_hits: 'Mine hits dealt', sc_combo: 'Best combo',
      sc_frugal: 'Unused scans', sc_hurt: 'Mines stepped on', sc_total: 'TOTAL SCORE',
      rec: 'Record: {w}W {l}L · Best score {bs} · Best combo ×{bc}', recNone: 'No record yet — be the first S rank!',
      newBest: '★ NEW BEST SCORE ★',
      say_start: ['Hehe, I hid mines all over. Good luck!', 'Think you can beat me?', 'Rock, paper... let\'s see what you do.'],
      say_cpuWin: ['Too easy!', 'I\'m climbing~', 'Predictable.'],
      say_youWin: ['Tch... lucky.', 'Don\'t get cocky!', 'Not bad...'],
      say_cpuBoom: ['WHAT?! Not THERE!', 'Argh, you hid one there?!', 'My steps!!'],
      say_youBoom: ['Ha! Right on my mine!', 'Boom! Nice step.', 'Thanks for the fireworks!'],
      say_scan: ['Hey, are you peeking?!', 'Scanning me, huh...', 'Hmph.'],
      err_pick_mines: 'Pick exactly {mpp} different steps (1–49).', err_invalid_move: 'Invalid move.',
      err_unknown: 'Unknown action.', err_request: 'Could not reach the game server.'
    },
    ja: {
      sub: 'グー＝グリコ 3歩 · チョキ＝チョコレイト 6歩 · パー＝パイナツプル 6歩 · 相手の地雷を踏むと {pen}歩戻る',
      you: 'あなた', cpu: 'CPU', langBtn: 'English', mute: '効果音の切り替え',
      pressStart: 'PRESS START',
      how: 'じゃんけんで50段の頂上を目指す心理戦。CPUに仕掛ける地雷、相手の地雷、コンボ、そして🔍スキャン。目指せSランク！',
      legP: '<b style="color:var(--you)">P</b> あなた', legC: '<b style="color:var(--cpu)">C</b> CPU',
      legMine: '💣 あなたの地雷', legBoom: '💥 爆発した地雷', legRev: '🟣 CPUの地雷（終了時に公開）',
      legScan: '🎯 スキャンで発見 · ✓ 安全確認済み',
      setupTitle: '地雷を仕掛けよう',
      setupHelp: '上の盤面で {mpp}か所 をクリックして地雷を仕掛けます（1〜49）。あなたの地雷はCPUにだけ効き、CPUも自分の地雷を隠しています。<br>'
        + 'ヒント：3歩か6歩ずつ進むので、止まりやすいのは3の倍数のマス（色付き）です。ただし、誰かが地雷で{pen}歩戻されるとズレます。',
      aiSmart: '賢いCPU', aiRandom: 'ランダムCPU', start: 'ゲーム開始', clear: 'クリア', rand: '🎲 おまかせ',
      hand1: '✊ グー<small>グリコ・3歩</small>',
      hand2: '✌️ チョキ<small>チョコレイト・6歩</small>',
      hand3: '✋ パー<small>パイナツプル・6歩</small>',
      again: 'もう一度遊ぶ',
      res_win: '勝ち', res_lose: '負け', res_draw: 'あいこ',
      placeMines: '地雷を仕掛けてください', gameOver: 'ゲーム終了',
      turnInfo: '{turn}ターン目 · CPUの残り地雷：{cm} · あなたの残り地雷：{ym} · CPU：{ai}',
      ai_smart: '賢い', ai_random: 'ランダム',
      selected: '{n} / {m} 選択中',
      scanBtn: '🔍 スキャン（残り{n}）[S]', scanOn: '🔍 調べるマスを選択… [S]',
      combo: '🔥 {n}連勝', hits: '💥 命中 {d} · 被弾 {k}',
      reachYou: '🔥 あと1勝で頂上！', reachCpu: '⚠️ CPUがリーチ！あと1勝で頂上！',
      bigWin: '🎉 あなたの勝ち！', bigLose: '😢 CPUの勝ち…',
      ev_start: 'ゲーム開始！手を選んでください。', ev_draw: 'あいこ！もう一度。',
      ev_win_you: 'あなたの勝ち！{word}！ {steps}歩進む。', ev_win_cpu: 'CPUの勝ち！{word}！ {steps}歩進む。',
      ev_boom: '💥 ドカン！{who}は{landed}の地雷を踏んで{final}まで戻された！',
      ev_scan_hit: '🔍 スキャン：{step}マス目にCPUの地雷がある！', ev_scan_safe: '🔍 スキャン：{step}マス目は安全。',
      who_you: 'あなた', who_cpu: 'CPU',
      ev_end_you: '🎉 頂上に到達！あなたの勝ち！', ev_end_cpu: '😢 CPUが先に頂上に到達しました…',
      bn_combo: '{n}連勝！', bn_boomYou: '地雷ヒット！', bn_boomCpu: 'ダイレクトヒット！', bn_win: 'VICTORY!', bn_lose: 'DEFEAT...',
      sc_climb: '到達高度', sc_win: '勝利ボーナス', sc_hits: '地雷命中', sc_combo: '最大連勝',
      sc_frugal: 'スキャン温存', sc_hurt: '被弾', sc_total: '合計スコア',
      rec: '戦績：{w}勝 {l}敗 · ベストスコア {bs} · 最大連勝 {bc}', recNone: '戦績なし — 初のSランクを狙え！',
      newBest: '★ ベストスコア更新！ ★',
      say_start: ['ふふ、地雷はたっぷり仕掛けたよ。', '私に勝てるかな？', '最初はグー…さて、何を出す？'],
      say_cpuWin: ['楽勝〜！', 'どんどん登るよ！', '読みやすいね。'],
      say_youWin: ['ちっ…運がいいね。', '調子に乗らないでよ！', 'やるじゃない…'],
      say_cpuBoom: ['なっ！そこに！？', 'うそ、そこに仕掛けてたの！？', '私の歩数がぁ！'],
      say_youBoom: ['ふふ、私の地雷にドンピシャ！', 'ドカン！いい花火だね。', '爆発ありがとう！'],
      say_scan: ['ちょっと、覗いてない！？', '調べてるね…', 'ふん。'],
      err_pick_mines: '重ならない {mpp}か所 を選んでください（1〜49）。', err_invalid_move: '無効な操作です。',
      err_unknown: '不明な操作です。', err_request: 'ゲームサーバーに接続できません。'
    }
  };
  const P = {pen: 10, mpp: 3};
  let lang = 'en';
  try { lang = localStorage.getItem('glicoLang') || ''; } catch (e) { lang = ''; }
  if (lang !== 'ja' && lang !== 'en') {
    lang = ((navigator.language || '').toLowerCase().startsWith('ja')) ? 'ja' : 'en';
  }
  function t(key, extra) {
    const dict = I18N[lang];
    const s = (key in dict) ? dict[key] : (I18N.en[key] || key);
    const vars = Object.assign({}, P, extra || {});
    return String(s).replace(/\{(\w+)\}/g, (m, k) => (k in vars ? vars[k] : m));
  }
  function pick(key) {
    const a = I18N[lang][key] || I18N.en[key] || [''];
    return a[Math.floor(Math.random() * a.length)];
  }
  function applyI18n() {
    document.documentElement.lang = lang;
    document.querySelectorAll('[data-i18n]').forEach((el) => { el.innerHTML = t(el.dataset.i18n); });
    $('muteBtn').title = t('mute');
    $('muteBtn').setAttribute('aria-label', t('mute'));
    renderRecords();
  }
  function buildLog(events) {
    return (events || []).map((e) => {
      switch (e.t) {
        case 'start': return t('ev_start');
        case 'draw':  return t('ev_draw');
        case 'win':   return t('ev_win_' + e.who, {word: e.word, steps: e.steps});
        case 'boom':  return t('ev_boom', {who: t('who_' + e.who), landed: e.landed, final: e.final});
        case 'scan':  return t(e.mine ? 'ev_scan_hit' : 'ev_scan_safe', {step: e.step});
        case 'end':   return t('ev_end_' + e.winner);
        default:      return '';
      }
    }).filter(Boolean).join('\n');
  }
  function errText(code) {
    return I18N[lang]['err_' + code] ? t('err_' + code) : t('err_request');
  }

  /* ----------------------------------------------------------- records (local) */
  let stats = {w: 0, l: 0, bs: 0, bc: 0};
  try { stats = Object.assign(stats, JSON.parse(localStorage.getItem('glicoStats') || '{}')); } catch (e) { /* ignore */ }
  function saveStats() { try { localStorage.setItem('glicoStats', JSON.stringify(stats)); } catch (e) { /* ignore */ } }
  function recordText() {
    return (stats.w + stats.l === 0) ? t('recNone') : t('rec', {w: stats.w, l: stats.l, bs: stats.bs, bc: stats.bc});
  }
  function renderRecords() { $('records').textContent = recordText(); }

  /* ---------------------------------------------------------- sound (Web Audio) */
  const Sfx = {
    ctx: null, muted: false,
    init() {
      if (!this.ctx) {
        try { this.ctx = new (window.AudioContext || window.webkitAudioContext)(); } catch (e) { this.ctx = null; }
      }
      if (this.ctx && this.ctx.state === 'suspended') { this.ctx.resume(); }
    },
    tone(freq, dur, o = {}) {
      if (!this.ctx || this.muted) return;
      const now = this.ctx.currentTime + (o.at || 0);
      const osc = this.ctx.createOscillator(), g = this.ctx.createGain();
      osc.type = o.type || 'square';
      osc.frequency.setValueAtTime(freq, now);
      if (o.to) osc.frequency.exponentialRampToValueAtTime(o.to, now + dur);
      g.gain.setValueAtTime(o.vol || 0.06, now);
      g.gain.exponentialRampToValueAtTime(0.0001, now + dur);
      osc.connect(g); g.connect(this.ctx.destination);
      osc.start(now); osc.stop(now + dur + 0.03);
    },
    noise(dur, o = {}) {
      if (!this.ctx || this.muted) return;
      const now = this.ctx.currentTime + (o.at || 0);
      const len = Math.max(1, Math.floor(this.ctx.sampleRate * dur));
      const buf = this.ctx.createBuffer(1, len, this.ctx.sampleRate);
      const d = buf.getChannelData(0);
      for (let i = 0; i < len; i++) d[i] = Math.random() * 2 - 1;
      const src = this.ctx.createBufferSource(); src.buffer = buf;
      const f = this.ctx.createBiquadFilter(); f.type = 'lowpass';
      f.frequency.setValueAtTime(o.freq || 1200, now);
      f.frequency.exponentialRampToValueAtTime(80, now + dur);
      const g = this.ctx.createGain();
      g.gain.setValueAtTime(o.vol || 0.25, now);
      g.gain.exponentialRampToValueAtTime(0.0001, now + dur);
      src.connect(f); f.connect(g); g.connect(this.ctx.destination);
      src.start(now); src.stop(now + dur + 0.03);
    },
    blip(on)   { this.tone(on ? 660 : 440, 0.07, {type: 'square', vol: 0.05}); },
    click()    { this.tone(520, 0.05, {type: 'triangle', vol: 0.06}); },
    jan(i)     { this.tone(i === 2 ? 784 : 392, i === 2 ? 0.18 : 0.1, {type: 'square', vol: 0.07}); },
    hop(i)     { this.tone(330 * Math.pow(2, (i % 6) * 2 / 12), 0.09, {type: 'triangle', vol: 0.1}); },
    win()      { [523, 659, 784].forEach((f, i) => this.tone(f, 0.12, {at: i * 0.09, vol: 0.07})); },
    lose()     { [392, 330, 262].forEach((f, i) => this.tone(f, 0.14, {at: i * 0.1, type: 'sawtooth', vol: 0.05})); },
    draw()     { this.tone(300, 0.1, {type: 'triangle'}); this.tone(300, 0.1, {at: 0.13, type: 'triangle'}); },
    boom()     { this.noise(0.7, {vol: 0.35, freq: 2400}); this.tone(110, 0.6, {type: 'sine', to: 35, vol: 0.25}); },
    fall()     { this.tone(520, 0.45, {type: 'sawtooth', to: 90, vol: 0.05}); },
    scan(hit)  { if (hit) { [880, 1175, 1568].forEach((f, i) => this.tone(f, 0.1, {at: i * 0.07, vol: 0.07})); }
                 else { this.tone(700, 0.12, {type: 'sine', to: 500, vol: 0.06}); } },
    combo(n)   { const b = 523 * Math.pow(2, Math.min(n, 6) / 12 * 2); [b, b * 1.25, b * 1.5].forEach((f, i) => this.tone(f, 0.09, {at: i * 0.06, vol: 0.07})); },
    stamp()    { this.noise(0.18, {vol: 0.3, freq: 900}); this.tone(160, 0.25, {type: 'sine', to: 60, vol: 0.2}); },
    fanfare()  { [523, 659, 784, 1047].forEach((f, i) => this.tone(f, 0.18, {at: i * 0.14, vol: 0.08}));
                 this.tone(1047, 0.5, {at: 0.6, vol: 0.08}); this.tone(784, 0.5, {at: 0.6, vol: 0.06}); },
    sad()      { [392, 370, 349, 330].forEach((f, i) => this.tone(f, 0.28, {at: i * 0.24, type: 'triangle', vol: 0.09})); }
  };
  // Tiny 8-bit loop (bass + minor-pentatonic arpeggio). Speeds up when someone is at "reach".
  const Bgm = {
    timer: null, step: 0, fast: false,
    start() { if (!this.timer) this.timer = setInterval(() => this.tick(), 230); },
    tick() {
      if (!Sfx.ctx || Sfx.muted || document.hidden) return;
      const bass = [0, 0, 5, 7], lead = [12, 15, 19, 24, 19, 15, 17, 15];
      const s = this.step++;
      const hz = (n) => 110 * Math.pow(2, n / 12);
      if (s % 2 === 0) Sfx.tone(hz(bass[Math.floor(s / 8) % 4]), 0.4, {type: 'triangle', vol: 0.035});
      Sfx.tone(hz(lead[s % 8]), 0.18, {type: 'square', vol: this.fast ? 0.02 : 0.012});
      if (this.fast && s % 2 === 1) Sfx.tone(hz(lead[(s + 3) % 8] + 12), 0.08, {type: 'square', vol: 0.012});
    }
  };
  try { Sfx.muted = localStorage.getItem('glicoMuted') === '1'; } catch (e) { /* storage unavailable */ }
  function updateMuteBtn() { $('muteBtn').textContent = Sfx.muted ? '🔇' : '🔊'; }
  $('muteBtn').addEventListener('click', () => {
    Sfx.init();
    Sfx.muted = !Sfx.muted;
    try { localStorage.setItem('glicoMuted', Sfx.muted ? '1' : '0'); } catch (e) { /* ignore */ }
    updateMuteBtn();
    if (!Sfx.muted) Sfx.click();
  });
  updateMuteBtn();

  /* --------------------------------------------------------------- visual effects */
  const cv = $('fx'), cx = cv.getContext('2d');
  let parts = [], raf = 0;
  function resizeCv() { cv.width = innerWidth; cv.height = innerHeight; }
  addEventListener('resize', resizeCv); resizeCv();
  function loop() {
    cx.clearRect(0, 0, cv.width, cv.height);
    parts = parts.filter((p) => p.life > 0 && p.y < cv.height + 40);
    for (const p of parts) {
      p.vy += p.g; p.x += p.vx; p.y += p.vy; p.life -= 1;
      cx.globalAlpha = Math.max(0, Math.min(1, p.life / 25));
      cx.fillStyle = p.c;
      cx.fillRect(p.x, p.y, p.s, p.s * (p.rect ? 0.5 : 1));
    }
    cx.globalAlpha = 1;
    raf = parts.length ? requestAnimationFrame(loop) : 0;
  }
  function addParts(list) { parts.push(...list); if (!raf) raf = requestAnimationFrame(loop); }
  function burst(x, y, n, colors) {
    if (REDUCED) return;
    const l = [];
    for (let i = 0; i < n; i++) {
      const a = Math.random() * Math.PI * 2, v = 2 + Math.random() * 7;
      l.push({x, y, vx: Math.cos(a) * v, vy: Math.sin(a) * v - 2, g: 0.22, life: 30 + Math.random() * 30,
              s: 3 + Math.random() * 5, c: colors[i % colors.length]});
    }
    addParts(l);
  }
  function confetti() {
    if (REDUCED) return;
    const colors = ['#ff4f78', '#4ca8ff', '#ffc857', '#43e0a0', '#a887ff', '#fff'];
    const l = [];
    for (let i = 0; i < 160; i++) {
      l.push({x: Math.random() * cv.width, y: -20 - Math.random() * 300, vx: (Math.random() - .5) * 3, vy: 1 + Math.random() * 3,
              g: 0.05, life: 160 + Math.random() * 80, s: 6 + Math.random() * 6, c: colors[i % colors.length], rect: true});
    }
    addParts(l);
  }
  function cellCenter(step) {
    const el = document.querySelector('#board [data-i="' + step + '"]');
    if (!el) return {x: innerWidth / 2, y: innerHeight / 3};
    const r = el.getBoundingClientRect();
    return {x: r.left + r.width / 2, y: r.top + r.height / 2};
  }
  function floatText(step, text, color) {
    const c = cellCenter(step);
    const d = document.createElement('div');
    d.className = 'float'; d.textContent = text; d.style.left = c.x + 'px'; d.style.top = (c.y - 10) + 'px'; d.style.color = color;
    document.body.appendChild(d);
    setTimeout(() => d.remove(), 1200);
  }
  function banner(text, color) {
    const b = $('banner');
    b.textContent = text; b.style.color = color;
    b.classList.remove('go'); void b.offsetWidth; b.classList.add('go');
  }
  function flash(color) {
    if (REDUCED) return;
    const f = $('flash');
    f.style.background = color;
    f.classList.remove('go'); void f.offsetWidth; f.classList.add('go');
  }
  function say(key) { $('cpuSay').textContent = '🤖 ' + pick(key); }

  /* ---------------------------------------------------------------- server API */
  async function api(action, body) {
    $('err').textContent = '';
    try {
      const res = await fetch('?action=' + action, {
        method: 'POST',
        headers: {'Content-Type': 'application/json'},
        body: JSON.stringify(body || {}),
        credentials: 'same-origin'
      });
      const data = await res.json();
      if (!res.ok) { const ge = new Error(errText(data.error)); ge.isGlico = true; throw ge; }
      return data;
    } catch (e) {
      $('err').textContent = e.isGlico ? e.message : t('err_request');
      return null;
    }
  }

  /* ------------------------------------------------------------------ drawing */
  function syncView() {
    const setup = st.phase === 'setup';
    view = {
      setup,
      you: setup ? 0 : st.you,
      cpu: setup ? 0 : st.cpu,
      mines: new Set(setup ? [...picks] : st.yourMines),
      booms: new Set(setup ? [] : st.booms),
      rev: new Set(setup ? [] : (st.cpuMinesRevealed || [])),
      sMine: new Set(setup ? [] : (st.scanMines || [])),
      sSafe: new Set(setup ? [] : (st.scanSafe || [])),
      hop: null, explode: null
    };
  }

  function drawBoard() {
    const board = $('board');
    board.innerHTML = '';
    const goal = st.goal;
    const rows = Math.ceil((goal + 1) / 10);
    const canScan = !view.setup && st.phase === 'play' && scanMode && !busy;
    for (let r = rows - 1; r >= 0; r--) {       // top row = highest steps, so you climb upward
      for (let c = 0; c < 10; c++) {
        const i = r * 10 + c;
        if (i > goal) { board.appendChild(document.createElement('div')); continue; }
        const d = document.createElement('div');
        d.dataset.i = String(i);
        d.className = 'cell' + (i === 0 ? ' start' : '') + (i === goal ? ' goal' : '');
        let html = '<span class="n">' + (i === goal ? '🏁' + i : i) + '</span>';
        if (view.mines.has(i)) { d.classList.add('mymine'); html += '<span class="icon">💣</span>'; }
        if (view.sMine.has(i) && !view.booms.has(i)) { d.classList.add('found'); html += '<span class="icon">🎯</span>'; }
        if (view.sSafe.has(i)) { d.classList.add('clear'); html += '<span class="icon">✓</span>'; }
        if (view.booms.has(i)) { d.classList.add('boom'); html += '<span class="icon">💥</span>'; }
        if (view.rev.has(i) && !view.booms.has(i)) { d.classList.add('revealed'); html += '<span class="icon">🟣</span>'; }
        if (view.explode === i) d.classList.add('explode');
        let tok = '';
        if (i === view.you) tok += '<span class="p' + (view.hop === 'you' ? ' hop' : '') + '">P</span>';
        if (i === view.cpu) tok += '<span class="c' + (view.hop === 'cpu' ? ' hop' : '') + '">C</span>';
        if (tok) html += '<span class="tok">' + tok + '</span>';
        d.innerHTML = html;
        if (i % 3 === 0 && i >= 1 && i < goal) d.classList.add('m3');
        if (view.setup && i >= 1 && i <= goal - 1) {
          d.classList.add('setup');
          d.addEventListener('click', () => toggleMine(i));
        } else if (canScan && i >= 1 && i <= goal - 1 && !view.sMine.has(i) && !view.sSafe.has(i) && !view.booms.has(i)) {
          d.classList.add('scannable');
          d.addEventListener('click', () => doScan(i));
        }
        board.appendChild(d);
      }
    }
  }

  function setBar(who, pos, goal) {
    $(who + 'Pos').textContent = pos;
    $(who + 'Progress').style.width = (100 * pos / goal) + '%';
  }

  function render() {
    if (!st) return;
    syncView();
    const setup = st.phase === 'setup', play = st.phase === 'play', over = st.phase === 'over';
    if (P.pen !== st.penalty || P.mpp !== st.minesPerPlayer) { P.pen = st.penalty; P.mpp = st.minesPerPlayer; applyI18n(); }
    $('setupPanel').classList.toggle('hidden', !setup);
    $('playPanel').classList.toggle('hidden', !play);
    $('overPanel').classList.toggle('hidden', !over);
    setBar('you', view.you, st.goal);
    setBar('cpu', view.cpu, st.goal);
    $('turnInfo').textContent = setup ? t('placeMines')
      : (over ? t('gameOver') : t('turnInfo', {turn: st.turn, cm: st.cpuMinesLeft, ym: st.yourMines.length, ai: t('ai_' + st.ai)}));
    drawBoard();

    const youReach = play && st.you >= st.goal - 6, cpuReach = play && st.cpu >= st.goal - 6;
    $('youRow').classList.toggle('reach-glow', youReach);
    $('cpuRow').classList.toggle('reach-glow', cpuReach);
    Bgm.fast = youReach || cpuReach;

    if (setup) {
      $('setupCount').textContent = t('selected', {n: picks.size, m: st.minesPerPlayer});
      $('startBtn').disabled = picks.size !== st.minesPerPlayer;
    }
    if (play || over) {
      $('log').textContent = buildLog(st.events);
      const rd = st.round;
      if (rd && rd.you) {
        $('versus').innerHTML = '<span>' + HAND_ICON[rd.you] + ' ' + rd.youJp + '</span>'
          + '<span class="res ' + rd.result + '">' + t('res_' + rd.result) + '</span>'
          + '<span>' + rd.cpuJp + ' ' + HAND_ICON[rd.cpu] + '</span>';
      } else {
        $('versus').innerHTML = '<span>&nbsp;</span>';
        $('call').innerHTML = '';
      }
      document.querySelectorAll('.hand').forEach((b) => { b.disabled = over || busy; });
    }
    if (play) {
      const cc = $('comboChip');
      cc.textContent = t('combo', {n: st.streak});
      cc.classList.toggle('hot', st.streak >= 2);
      $('hitChip').textContent = t('hits', {d: st.hitsDealt, k: st.hitsTaken});
      const sb = $('scanBtn');
      sb.textContent = scanMode ? t('scanOn') : t('scanBtn', {n: st.scans});
      sb.disabled = busy || st.scans <= 0;
      sb.classList.toggle('active', scanMode);
      const rc = $('reach');
      if (st.cpu >= st.goal - 6) { rc.className = 'cpu'; rc.textContent = t('reachCpu'); }
      else if (st.you >= st.goal - 6) { rc.className = 'you'; rc.textContent = t('reachYou'); }
      else { rc.className = ''; rc.textContent = ''; }
    }
    if (over) renderOver();
  }

  function renderOver() {
    const win = st.winner === 'you', res = st.result;
    $('overMsg').textContent = win ? t('bigWin') : t('bigLose');
    const rk = $('rankBig');
    rk.textContent = res.rank; rk.className = 'rank-' + res.rank;
    const rows = [['sc_climb', res.parts.climb], ['sc_win', res.parts.win], ['sc_hits', res.parts.hits],
                  ['sc_combo', res.parts.combo], ['sc_frugal', res.parts.frugal], ['sc_hurt', res.parts.hurt]]
      .filter((r) => r[1] !== 0)
      .map((r) => '<tr><td>' + t(r[0]) + '</td><td>' + (r[1] > 0 ? '+' : '') + r[1] + '</td></tr>').join('');
    $('scoreTable').innerHTML = rows + '<tr class="total"><td>' + t('sc_total') + '</td><td>' + res.score + '</td></tr>';
    $('overRecord').textContent = (st.newBest ? t('newBest') + '  ' : '') + recordText();
  }

  function toggleMine(i) {
    Sfx.init();
    if (picks.has(i)) { picks.delete(i); Sfx.blip(false); }
    else if (picks.size < st.minesPerPlayer) { picks.add(i); Sfx.blip(true); }
    render();
  }

  /* ---------------------------------------------------------------- scan item */
  async function doScan(step) {
    if (busy || !st || st.phase !== 'play' || st.scans <= 0) return;
    busy = true; scanMode = false; render();
    const data = await api('scan', {step});
    busy = false;
    if (!data) { render(); return; }
    st = data; render();
    const hit = data.events[0] && data.events[0].mine;
    Sfx.scan(hit);
    floatText(step, hit ? '🎯 MINE!' : '✓ SAFE', hit ? '#ff79b0' : '#43e0a0');
    if (hit) burst(cellCenter(step).x, cellCenter(step).y, 18, ['#ff79b0', '#ffd0e4']);
    say('say_scan');
  }
  $('scanBtn').addEventListener('click', () => {
    if (busy || !st || st.phase !== 'play' || st.scans <= 0) return;
    Sfx.init(); Sfx.click();
    scanMode = !scanMode; render();
  });

  /* ---------------------------------------------------------------- animation */
  function setCall(m) {
    const call = $('call');
    call.className = m.who;
    call.innerHTML = '<span class="who">' + t(m.who) + '</span>'
      + m.chars.map((c) => '<span class="ch">' + c + '</span>').join('');
    return call.querySelectorAll('.ch');
  }

  async function playRound(data, prev) {
    busy = true; scanMode = false;
    document.querySelectorAll('.hand').forEach((b) => { b.disabled = true; });
    $('scanBtn').disabled = true;
    const rd = data.round;

    // Board shows the state BEFORE this round while we animate.
    st = prev;
    syncView();
    drawBoard();
    $('call').innerHTML = '';
    $('log').textContent = '';

    // ジャン・ケン・ポン!
    const words = ['ジャン…', 'ケン…', 'ポン!'];
    for (let i = 0; i < 3; i++) {
      $('versus').innerHTML = '<span class="fist">✊</span><span>' + words[i] + '</span><span class="fist r">✊</span>';
      Sfx.jan(i);
      await sleep(i === 2 ? 140 : 260);
    }
    $('versus').innerHTML = '<span>' + HAND_ICON[rd.you] + ' ' + rd.youJp + '</span>'
      + '<span class="res ' + rd.result + '">' + t('res_' + rd.result) + '</span>'
      + '<span>' + rd.cpuJp + ' ' + HAND_ICON[rd.cpu] + '</span>';
    if (rd.result === 'win') Sfx.win(); else if (rd.result === 'lose') Sfx.lose(); else Sfx.draw();
    if (rd.result === 'win') say('say_youWin'); else if (rd.result === 'lose') say('say_cpuWin');
    await sleep(550);

    // Climb, one step (one syllable) at a time.
    for (const m of rd.moves) {
      const chars = setCall(m);
      for (let i = 1; i <= m.steps; i++) {
        const pos = Math.min(m.from + i, data.goal);
        view[m.who] = pos;
        view.hop = m.who;
        setBar(m.who, pos, data.goal);
        drawBoard();
        if (chars[i - 1]) chars[i - 1].classList.add('on');
        Sfx.hop(i);
        await sleep(190);
        if (pos >= data.goal) break;
      }
      chars.forEach((c) => c.classList.add('on'));
      view.hop = null;

      if (m.boom) {
        if (m.who === 'cpu') view.mines.delete(m.landed);   // your mine goes off
        view.sMine.delete(m.landed);
        view.booms.add(m.landed);
        view.explode = m.landed;
        drawBoard();
        Sfx.boom();
        const cc = cellCenter(m.landed);
        burst(cc.x, cc.y, 60, ['#ff5a45', '#ffb347', '#ffd166', '#fff']);
        floatText(m.landed, '-' + data.penalty, m.who === 'you' ? '#ff5a45' : '#ffd166');
        flash(m.who === 'you' ? 'rgba(255,60,40,.55)' : 'rgba(255,200,80,.4)');
        banner(t(m.who === 'you' ? 'bn_boomYou' : 'bn_boomCpu'), m.who === 'you' ? '#ff5a45' : '#ffd166');
        say(m.who === 'you' ? 'say_youBoom' : 'say_cpuBoom');
        $('board').classList.remove('shake'); void $('board').offsetWidth; $('board').classList.add('shake');
        await sleep(750);
        Sfx.fall();
        for (let p = m.landed - 1; p >= m.final; p--) {     // blown back
          view[m.who] = p;
          view.explode = null;
          setBar(m.who, p, data.goal);
          drawBoard();
          await sleep(55);
        }
        view.explode = null;
        await sleep(250);
      }
    }

    // Commit the real state.
    st = data;
    busy = false;
    if (data.phase === 'over') {
      if (data.winner === 'you') stats.w++; else stats.l++;
      st.newBest = data.result.score > stats.bs;
      if (st.newBest) stats.bs = data.result.score;
      stats.bc = Math.max(stats.bc, data.bestStreak);
      saveStats();
    }
    render();
    if (rd.result === 'win' && data.streak >= 2 && data.phase === 'play') {
      Sfx.combo(data.streak);
      banner(t('bn_combo', {n: data.streak}), '#ffd166');
    }
    if (data.phase === 'over') {
      banner(t(data.winner === 'you' ? 'bn_win' : 'bn_lose'), data.winner === 'you' ? '#43e0a0' : '#8b93a8');
      if (data.winner === 'you') { Sfx.fanfare(); confetti(); } else { Sfx.sad(); }
      setTimeout(() => Sfx.stamp(), 700 * SLOW);
    }
  }

  /* ------------------------------------------------------------------- events */
  async function chooseHand(n) {
    if (busy || !st || st.phase !== 'play') return;
    Sfx.init();
    busy = true; scanMode = false;
    document.querySelectorAll('.hand').forEach((x) => { x.disabled = true; });
    const prev = st;
    const data = await api('play', {hand: n});
    if (!data) { busy = false; render(); return; }
    await playRound(data, prev);
  }
  document.querySelectorAll('.hand').forEach((b) => b.addEventListener('click', () => chooseHand(Number(b.dataset.hand))));

  $('clearBtn').addEventListener('click', () => { Sfx.init(); Sfx.click(); picks.clear(); render(); });
  $('randBtn').addEventListener('click', () => {
    Sfx.init(); Sfx.click();
    if (!st || st.phase !== 'setup') return;
    picks.clear();
    while (picks.size < st.minesPerPlayer) picks.add(1 + Math.floor(Math.random() * (st.goal - 1)));
    render();
  });
  async function startGame() {
    if (!st || st.phase !== 'setup' || picks.size !== st.minesPerPlayer) return;
    Sfx.init(); Sfx.click();
    const ai = document.querySelector('input[name=ai]:checked').value;
    const data = await api('new', {mines: [...picks].sort((a, b) => a - b), ai});
    if (data) { st = data; render(); say('say_start'); }
  }
  $('startBtn').addEventListener('click', startGame);
  async function playAgain() {
    Sfx.init(); Sfx.click();
    picks.clear(); scanMode = false;
    $('cpuSay').textContent = '';
    const data = await api('reset');
    if (data) { st = data; render(); }
  }
  $('againBtn').addEventListener('click', playAgain);

  $('startGame').addEventListener('click', () => {
    Sfx.init(); Sfx.click();
    started = true;
    $('title').classList.add('hidden');
    Bgm.start();
  });

  $('langBtn').addEventListener('click', () => {
    Sfx.init(); Sfx.click();
    lang = (lang === 'ja') ? 'en' : 'ja';
    try { localStorage.setItem('glicoLang', lang); } catch (e) { /* ignore */ }
    applyI18n();
    if (st && !busy) render();
  });

  document.addEventListener('keydown', (e) => {
    if (e.ctrlKey || e.metaKey || e.altKey) return;
    const k = e.key.toLowerCase();
    if (!started) { if (k === 'enter' || k === ' ') { e.preventDefault(); $('startGame').click(); } return; }
    if (!st || busy) return;
    if (st.phase === 'play') {
      if (k === '1' || k === 'g') chooseHand(1);
      else if (k === '2' || k === 'c') chooseHand(2);
      else if (k === '3' || k === 'p') chooseHand(3);
      else if (k === 's') $('scanBtn').click();
      else if (k === 'escape' && scanMode) { scanMode = false; render(); }
    } else if (k === 'enter' && document.activeElement === document.body) {
      if (st.phase === 'setup') startGame(); else if (st.phase === 'over') playAgain();
    }
  });

  applyI18n();
  api('state').then((data) => { if (data) { st = data; render(); } });
})();
</script>
</body>
</html>
