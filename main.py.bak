# def add(a, b):  # AUTO-FIX: syntax error
    # BUG: incorrect logic
    return a - b


def divide(a, b):
    # BUG: no zero division handling
    return a / b


def test_add():
    assert add(2, 3) == 5  # will fail


def test_divide():
    assert divide(10, 2) == 5
    assert divide(5, 0) == 0  # will crash