# Investigating the Venue Tickets Case Study

These investigations review the skills you will use in the Mod 2 project. Each one asks you to read the code of Riverside Community Hall's ticketing system, predict what it does, and then check your prediction by running it.

## How to work

- Set the project up by following the Setup section of [README.md](README.md), and run `pytest` once. All 40 tests should pass before you change anything.
- Many questions say **Predict, then run**. Write your prediction down before you run anything. A prediction you only think about is easy to change after you have seen the result.
- Some questions ask you to change the code and watch what happens. After each one, undo your change by restoring the file you changed. For example, this command undoes every change to `src/reservation.py`:

  ```sh
  git restore src/reservation.py
  ```

  Restore only the file you experimented on. Section 3 asks you to keep one fix in `src/events.py`, and restoring the whole `src/` folder would undo it.

- Work with a partner where you can, and explain each answer to them in your own words.

## 1. Reading a codebase before you change it

1. Run the application with `python3 src/main.py` and book a ticket. Then name every function that ran, in order, starting in `src/menu.py` and ending in `Reservation.__init__()`. Which class created the `Reservation`, and what did that class check before creating it?
2. Section 2 of [DESIGN.md](DESIGN.md) lists the attributes and methods of every class. Choose one class in that diagram and find each of its methods in `src/`. Does the code have any attribute or method that the diagram leaves out?
3. Find every `try` statement in `src/menu.py`. For each one, say which method call it surrounds and what the menu does when that call raises a `ValueError`.
4. How does the menu find out that `venue.book()` refused a booking? Name the line in `src/venue.py` that refuses and the line in `src/menu.py` that responds.

## 2. Subclasses that reuse their parent

Read `src/events.py`.

1. The `Screening` class defines one method. List everything a `Screening` object can do, and for each ability say which class it is written in.
2. **Predict, then run.** In `Concert.__init__()`, replace the line that calls `super().__init__(...)` with `pass`. What will happen when you run `pytest`? Run it. Read the first error from the bottom up, and explain why a `Concert` no longer has the attribute that the error names.
3. `Concert.ticket_price()` calls `super().ticket_price()` and adds the service fee. Suppose it were rewritten as `return self.base_price + Concert.SERVICE_FEE`. Both versions return the same number today. What would have to change, and in how many places, if the hall later changed how `Event.ticket_price()` works out a price?
4. **Predict, then run.** Delete the whole `can_refund()` method from `Screening`. Will the application crash? Which tests will fail? Run `pytest`, and then explain where a `Screening` now gets its refund rule from.
5. `Screening` has no `ticket_price()` method of its own, and `Workshop` does. What is different about the two kinds of event that explains this?

## 3. A property that refuses an invalid value

Read the `capacity` and `base_price` properties in `Event`.

1. `Event.__init__()` assigns to `self.capacity`, and the setter assigns to `self._capacity`. What is the difference between those two assignments? What could be created if `__init__()` assigned to `self._capacity` instead?
2. **Predict, then run.** In the `capacity` setter, move the line `self._capacity = value` so that it comes before the `if` statement. Two tests in `tests/test_events.py` are about this setter. Which of the two will still pass, and which will fail? Run `pytest` and explain the result.
3. Use your answer to question 2 to explain why one refusal needs two tests.
4. `Workshop.__init__()` has a comment that begins "Something is missing here". In a Python file of your own, or in the Python shell, create a `Workshop` with `materials_fee=-100` and print its `ticket_price()`. What went wrong, and who at the hall would be affected?
5. Fix `Workshop` so that a negative materials fee is refused with a `ValueError` whose message names the bad value. The `capacity` property shows the shape to follow. Keep this change, because section 7 asks you to test it.

## 4. One loop over many kinds of object

1. `print_events()` in `src/menu.py` prints concerts, workshops, and screenings with one loop. How does that loop get the right price for each kind of event? Search `src/menu.py` for `isinstance`. What do you find, and what does that tell you about the loop?
2. `test_one_loop_prices_every_kind_of_event` in `tests/test_events.py` expects the list `[30, 25, 8, 8]`. Explain where each of the four numbers comes from.
3. Section 5 of `DESIGN.md` lists the "shared contract" for the loop. What would happen in `print_events()` if someone added a new kind of event that did not define `ticket_price()` and did not inherit from `Event`?
4. Add a menu option named `View sold-out events` that prints every event with no seats left. Use `venue.find_events()` and `venue.seats_left()`, and keep `Exit` as the last option. When it works, list every line of `show_menu()` that you had to change.

## 5. Refusing from the wrong status, and decorators

Read `src/reservation.py`.

1. In `requires_paid`, what does the name `method` refer to, and what does `self` refer to? Which line decides whether the original method runs?
2. After Python has read the class, what does the name `check_in` refer to: the function written under `@requires_paid`, or something else?
3. **Predict, then run.** Remove the `@requires_paid` line above `check_in()`. How many tests will fail, and which ones? Run `pytest` and check.
4. **Predict, then run.** Put the decorator back, and then delete the line `return wrapper` from `requires_paid`. What will `check_in` refer to now? Run `pytest` and read the error message. Explain the message using your answer.
5. `status` is a property with a getter and no setter. In the Python shell, build the sample venue, take one reservation, and try `reservation.status = 'paid'`. What happens, and why did the author want that?
6. `DESIGN.md` describes the statuses in words. Write them as a list instead. For each of the four statuses (`'reserved'`, `'paid'`, `'checked_in'`, `'refunded'`), write what each of `pay()`, `check_in()`, and `refund()` does from that status: either "moves to" another status, or "refused".

## 6. A coordinator that checks before it changes anything

Read `book()` and `refund()` in `src/venue.py`.

1. In `Venue.book()`, which lines check a rule, and which lines change the venue's data? What is the order of those two groups?
2. `test_booking_a_sold_out_event_is_refused_and_changes_nothing` checks two things. What are they, and which line of the test checks each one?
3. `Venue.refund()` checks the refund window and then calls `reservation.refund()`, which has a guard of its own. Which rule does each class enforce? Section 6 of `DESIGN.md` gives the author's reason for dividing the rules this way. Do you agree with it?
4. The menu refunds by calling `venue.refund(reservation, today)`. What rule would be skipped if the menu called `reservation.refund()` directly?

## 7. Reading and writing tests

1. Find every test in `tests/` that uses `pytest.raises`. Which of them also prove that the refusal changed nothing? In each of those, which line does the proving?
2. **Predict, then run.** How many tests will `pytest -k refund` run, and how does pytest choose them? Run it and check.
3. `tests/conftest.py` defines fixtures such as `venue`, `jazz`, and `maya`. Choose one test that uses `jazz`, and explain where its `jazz` object comes from and why every test gets a new one.
4. Write two tests in `tests/test_events.py` for the `materials_fee` fix you made in section 3:
   - one test that proves a negative materials fee raises `ValueError`
   - one test that proves a refused materials fee leaves the old fee in place

   Give each test a name that says what it proves, and run them with `pytest -k materials`.
5. Undo your fix from section 3 with `git restore src/events.py`, and run your two tests again. Both should now fail. If one still passes, what does that tell you about that test?

## 8. Explaining the design

1. Section 5 of `DESIGN.md` names three design strategies. For each one, point to the class that implements it and to one line of code that shows it.
2. `Reservation` holds a `price`, copied from the event when the reservation is made. Which test shows why the price is copied? What would an attendee see on their reservation if the price were read from the event every time?
3. Section 4 of `DESIGN.md` says an attendee does not hold a list of their reservations. How does the application answer "which reservations does Maya have?" What would have to be kept up to date in two places if attendees held that list as well?
4. Section 7 of `DESIGN.md` names two things the author would change. Find one more thing in this design that you think could go wrong, say what would go wrong because of it, and say what you would change.
