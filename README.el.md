# Twitch TV για Linux

Η αυθεντική τηλεοπτική διεπαφή του Twitch σε Linux host, με fullscreen και πλοήγηση για χειριστήριο.

**Λειτουργικό preview.** Η αυθεντική Guest αρχική και ο live κατάλογος εμφανίζονται στον Linux host. Η συλλογή τεκμηριώνει αυτές τις οθόνες· η αναπαραγωγή από το πακέτο, η σύνδεση λογαριασμού και ο χειρισμός χρειάζονται περαιτέρω δοκιμές σε συσκευές.

[English](README.md) · [Όλα τα apps](https://github.com/SteamDeckConsoleAPPS) · [Releases](https://github.com/SteamDeckConsoleAPPS/Twitch-TV-Linux/releases)

<!-- release-status:start -->
**AppImage:** [Λήψη 0.1.0-preview.1](https://github.com/SteamDeckConsoleAPPS/Twitch-TV-Linux/releases/tag/v0.1.0-preview.1) για Linux x86_64. Το release περιλαμβάνει το αρχείο, τις πληροφορίες build και SHA-256 checksums. Οι έλεγχοι πακέτου ολοκληρώθηκαν· η αναπαραγωγή σε πραγματικό Steam Deck παραμένει χωριστή δοκιμή.
<!-- release-status:end -->

## Δυνατότητες

- Αυθεντικό TV frontend και μενού από τον πάροχο.
- Ιδιωτικό προφίλ εφαρμογής, χωρίς ενσωματωμένο λογαριασμό ή token.
- Πληκτρολόγιο, ποντίκι και μετάφραση standard χειριστηρίου.
- Αναλογικό TV layout, fullscreen με F11 και αναγνώριση Steam Gaming Mode.
- Renderer sandbox, context isolation και περιορισμός εξωτερικής πλοήγησης.

## Εικόνες εφαρμογής

<table>
<tr><td width="50%"><img src="docs/screenshots/twitch-tv-guest-home.png" alt="Αυθεντική Guest αρχική Twitch TV και live κατάλογος." width="480" /><br />Αυθεντική Guest αρχική Twitch TV και live κατάλογος.</td><td width="50%"><img src="docs/screenshots/twitch-tv-consent.png" alt="Αυθεντικές επιλογές cookies και διαφήμισης Twitch." width="480" /><br />Αυθεντικές επιλογές cookies και διαφήμισης Twitch.</td></tr>
</table>

## Δοκιμή σε Steam Deck / Linux

Κατέβασε το AppImage από τα Releases όταν υπάρχει ελεγμένο asset, κάνε το εκτελέσιμο και άνοιξέ το πρώτα στο Desktop Mode. Πρόσθεσέ το στο Steam ως native Linux non-Steam game, **χωρίς Proton**. Ακολούθησε τις κανονικές οθόνες σύνδεσης της υπηρεσίας. Για το πρώτο setup χρειάζεται internet· ορισμένα playback runtimes ζητούν μία επανεκκίνηση.

Αν δεν υπάρχει FUSE, το `--appimage-extract-and-run` είναι η εναλλακτική των AppImages που το υποστηρίζουν. Κράτησε ενεργό το sandbox. Η φυσική δοκιμή κάθε app/έκδοσης/handheld παραμένει ξεχωριστή από την επιβεβαίωση λειτουργίας σε development PC.

## Χειρισμός

D-pad / αριστερός μοχλός → βελάκια · A → Enter · B → πίσω όπου υποστηρίζεται · F11 → fullscreen. Η συμπεριφορά φυσικού χειριστηρίου εξαρτάται από app και build.

## Έλεγχοι και όρια

Σύνδεση λογαριασμού, ποιότητα stream, πολύωρη χρήση και φυσικό Steam Deck χρειάζονται επαναλήψιμη κάλυψη στο πακεταρισμένο candidate. Η εμφάνιση καταλόγου δεν αποδεικνύει από μόνη της αναπαραγωγή. Ο host κρατά το πραγματικό Linux/Electron User-Agent και δεν εισάγει manufacturer bridge.

[Research and verification](docs/research.md)

<details>
<summary>Ανάπτυξη από τον πηγαίο κώδικα</summary>

Χρησιμοποίησε την έκδοση runtime που ορίζει το repository και Node.js 22.12+.

```sh
npm ci
npm test
npm run check
npm start
```

Το `--fullscreen` ζητά πλήρη οθόνη. Το `--native-input` απενεργοποιεί τον πρόσθετο translator χειριστηρίου. Ο source έλεγχος δεν ανοίγει παράθυρο ή συνεδρία λογαριασμού.

</details>

## Άδεια και αναφορές

Ο κώδικας της εφαρμογής και του χειριστηρίου διατίθεται με MIT από τους συντελεστές SteamDeckConsoleAPPS. Η διεπαφή, το περιεχόμενο και τα εμπορικά σήματα του Twitch ανήκουν στους αντίστοιχους δικαιούχους. Το ανεξάρτητο αυτό έργο δεν συνδέεται επίσημα με το Twitch ή την Amazon.
