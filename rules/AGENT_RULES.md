# Agent rules: @shaquillehinds/react-native-menu-modal

Rules for AI coding agents writing code against this package. They describe the
current source.

The failure mode that matters most here is code that typechecks and does
nothing. Layout props on `<MenuModal>` style the menu and leave the trigger
untouched (rule 1). `dismiss()` is a no-op unless the option opted out of
auto-dismiss (rule 2). `onPress` and `onLongPress` are only attached in the
matching `activateOn` mode (rule 3). Read those three before writing anything.

## 0. Non-negotiables

1. Never put layout props or `style` on `<MenuModal>` expecting them to affect the trigger. They go to the menu container.
2. Always pass `backgroundColor` and `options`. Both are required.
3. Give every option an `onOptionPress` (or `onOptionLongPress`). An option without a handler is inert and does not close the menu.
4. Never call `dismiss()` to close a menu that already auto-dismissed. It closed before your handler ran.
5. Any option that awaits before closing must set `disableDismissOnOptionPress: true` and call `dismiss()` itself.
6. Under a menu-level `disableDismissOnPress`, an option auto-dismisses only with an explicit `disableDismissOnOptionPress: false`.
7. Give every generated option a stable `id`.
8. Never invent props. There is no `disabled`, `visible`, `onOpen`, `onClose`, `onDismiss`, `anchor`, `triggerStyle`, `destructive` or `icon`. The full surface is in section 9.
9. Import only from `@shaquillehinds/react-native-menu-modal`. Do not deep-import `src/` or `lib/` paths.
10. Use a non-interactive element as the trigger child (`Text`, `View`, an icon). Do not wrap a `Button`, `Pressable` or `TouchableOpacity`.
11. `refMenuModal.current.open()` requires page coordinates and does not call `onPress` / `onLongPress`. The children still open the menu when a ref is supplied.

## 1. Every layout prop on `<MenuModal>` styles the menu, never the trigger

`MenuModal` renders a fragment with two siblings: a `Press` wrapping `children`,
and a `SpotModal` wrapping a `Layout`. All remaining props (`...props`) and
`style` go to that inner `Layout`. The trigger `Press` receives only
`disableAnimation`, `stopPropagation` and the press handler. It has no style
hook.

```tsx
// ❌ flex: 1 and the padding land on the floating menu
<MenuModal style={{ flex: 1 }} padding={[1, 2]} backgroundColor="#fff" options={options}>
  <Text>Row</Text>
</MenuModal>

// ✅ size the trigger from inside or outside
<View style={{ flex: 1 }}>
  <MenuModal backgroundColor="#fff" options={options}>
    <View style={styles.row}><Text>Row</Text></View>
  </MenuModal>
</View>
```

Consequences:

- The trigger wrapper sizes to its content. A child with `flex: 1` has no flex
  parent to grow into, because its parent is the `Press`.
- `MenuModal` returns a fragment. In a parent with `gap` or `space-between`,
  the `SpotModal` sibling is a second child of that parent. Wrap `MenuModal` in
  a `View` when the parent layout counts children.
- The trigger `Press` has `stopPropagation`. Do not rely on a touchable ancestor
  (a pressable list row, for example) also firing when the trigger is pressed.
- With `activateOn="long-press"`, the trigger has no `onPress` handler at all.

## 2. Dismiss logic

The per-option handler is:

```ts
const keepOpen = disableDismissOnOptionPress ?? disableDismissOnPress ?? false;
if (!keepOpen) setShow(false);
handler({ index, title, subTitle, id, dismiss });
```

The menu-level flag is the default. An explicit option-level value overrides it
in either direction.

| `disableDismissOnPress` (menu) | `disableDismissOnOptionPress` (option) | Result on press           |
| ------------------------------ | -------------------------------------- | ------------------------- |
| unset                          | unset                                  | closes, then handler runs |
| unset                          | `true`                                 | stays open                |
| `true`                         | unset                                  | stays open                |
| `true`                         | `true`                                 | stays open                |
| `true`                         | `false`                                | closes, then handler runs |

Rules that follow:

- The close is requested before the handler is called. When the menu
  auto-dismisses, `dismiss()` is a no-op.
- The handler's return value is ignored. A returned promise is not awaited and a
  rejection is unhandled. Catch inside the handler.
- The same logic applies to `onOptionLongPress`. `disableDismissOnOptionPress`
  covers both despite its name.
- An option with neither handler gets `onPress={undefined}` and
  `onLongPress={undefined}`. It renders, does nothing and does not close the
  menu. There is no `disabled` prop either. Filter options out of the array
  instead.

```tsx
// ❌ the menu is already closed when saveData starts, and dismiss() does nothing
{ title: 'Save', onOptionPress: async ({ dismiss }) => { await saveData(); dismiss(); } }

// ✅ keep it open during the work, then close
{
  id: 'save',
  title: 'Save',
  disableDismissOnOptionPress: true,
  onOptionPress: async ({ dismiss }) => {
    try { await saveData(); } catch (e) { report(e); } finally { dismiss(); }
  },
}
```

```tsx
// ❌ "Done" stays open. Unset inherits the menu-level true.
<MenuModal disableDismissOnPress options={[
  { id: 'a', title: 'Toggle A', onOptionPress: toggleA },
  { id: 'done', title: 'Done', onOptionPress: noop },
]} />

// ✅ explicit false opts back in
<MenuModal disableDismissOnPress options={[
  { id: 'a', title: 'Toggle A', onOptionPress: toggleA },
  { id: 'done', title: 'Done', disableDismissOnOptionPress: false, onOptionPress: noop },
]} />
```

## 3. Trigger callbacks are mode-gated and cannot cancel the open

| `activateOn`        | `onPress` prop         | `onLongPress` prop     |
| ------------------- | ---------------------- | ---------------------- |
| `'press'` (default) | fires, then menu opens | never fires            |
| `'long-press'`      | never fires            | fires, then menu opens |

- The callback receives no arguments. The touch event is not forwarded.
- The callback is not awaited. The menu opens in the same tick regardless of
  what the callback returns.
- There is no way to veto the open from the callback. To block the menu
  conditionally, render the child without `MenuModal`.
- There are no open/close lifecycle callbacks. `onPress` / `onLongPress` is the
  only open signal. Nothing reports a backdrop dismiss.

```tsx
// ❌ haptic never fires. Default activateOn is 'press'.
<MenuModal onLongPress={haptic} backgroundColor="#fff" options={options}>

// ✅
<MenuModal activateOn="long-press" onLongPress={haptic} backgroundColor="#fff" options={options}>
```

## 4. `refMenuModal`

```ts
type MenuModalRef = {
  open: (props: { pageX: number; pageY: number }) => void;
  close: () => void;
};
```

- The prop is `refMenuModal`. `MenuModal` is a plain function component. A `ref`
  prop does nothing.
- `open()` requires page coordinates. There is no anchor-to-trigger mode. Take
  them from a press event, or measure a view with `measureInWindow`.
- `open()` does not call the `onPress` / `onLongPress` props.
- Supplying a ref does not disable the trigger. The children still open the
  menu. For a ref-only menu, render `MenuModal` with no children (`children`
  is typed by essentials' `LayoutProps`).
- `ref.current` is `null` until mount. Always call through `?.`.
- The prop type is `React.MutableRefObject<MenuModalRef | null>`. Create it with
  `useRef<MenuModalRef | null>(null)`.

```tsx
// ❌ no coordinates, and ref instead of refMenuModal
<MenuModal ref={menuRef} backgroundColor="#fff" options={options} />
menuRef.current.open();

// ✅ open from another element, at the point that was touched
const menuRef = useRef<MenuModalRef | null>(null);

<Pressable
  onPress={(e) =>
    menuRef.current?.open({ pageX: e.nativeEvent.pageX, pageY: e.nativeEvent.pageY })
  }
>
  <Text>More</Text>
</Pressable>
<MenuModal refMenuModal={menuRef} backgroundColor="#fff" options={options} />
```

Prefer wrapping the trigger as `MenuModal` children. Use the ref only when the
opener cannot be a child, or when the menu must close from outside
(`close()` on navigation, for example).

## 5. Keys and ids

- React key per option is `id`, falling back to `` `${title}-${index}` `` when
  `id` is falsy. Duplicate titles no longer collide, but the fallback is
  index-based, so rows remount when options are inserted, removed or reordered.
- For generated or dynamic lists, always set a stable `id`.
- `id` is passed back in the handler argument. Use it to identify the option.
  `index` is the position in the array passed on that render, so it shifts when
  options are filtered.

```tsx
// ❌ index-based keys, and the handler cannot tell which file without a closure
options={files.map((f) => ({ title: f.name, onOptionPress: openFile }))}

// ✅
options={files.map((f) => ({ id: f.id, title: f.name, onOptionPress: ({ id }) => openFile(id) }))}
```

The component does no memoization. `useMemo` on `options` and `useCallback` on
handlers are optional and change nothing inside the package.

## 6. Styling and override order

Menu container:

```tsx
<Layout padding={[2, 5]} {...props} style={[containerStyle, props.style]} />
// containerStyle = { borderRadius: 15, backgroundColor, overflow: scrollable ? 'hidden' : undefined }
```

- `padding` is a default placed before the spread. Passing `padding` replaces it.
- `style` is last in the array, so it beats `borderRadius: 15`, the
  `backgroundColor` prop and `overflow`.
- To change the radius, use `style={{ borderRadius: 20 }}`. A
  `borderRadius={20}` prop goes to `Layout` as a prop while
  `containerStyle.borderRadius: 15` sits in the `style` array. Which one wins is
  decided inside essentials' `Layout`. `style` is the path this package
  guarantees.
- `overflow: 'hidden'` is only set when `scrollable` is truthy. A non-scrollable
  menu whose options have their own background colours draws square corners over
  the rounded container. Add `style={{ overflow: 'hidden' }}`.
- `backgroundColor` sets the container colour and nothing else. Text colours do
  not adapt. On a dark menu, set `titleProps.customColor` on every option.

Option row:

```tsx
<Layout flexDirection="row" center {...rest} />
```

- Any extra key on an option object is forwarded as a `LayoutProps` prop for
  that row. `flexDirection` and `center` are defaults and can be overridden.
- Rows have no padding by default. The visible spacing between rows is the
  separator's margin, which is outside the touch target. Add per-option
  `padding` to enlarge the target.
- Option props live in an object literal. Write `padding: [1, 0]`. JSX syntax
  such as `padding={[1, 0]},` inside an option is a syntax error.

Text:

- `<Title {...titleProps}>`. This package sets no defaults on it. `fontSize` is
  `'titleS' | 'titleL'`.
- `<Body customColor="#888888" fontSize="bodyL" {...subTitleProps}>`. Both
  defaults are overridable. `fontSize` is `'bodyS' | 'bodyL'`.
- An empty-string `subTitle` renders nothing.
- Title and subtitle sit in a plain `View` between `leftComponent` and
  `rightComponent`. There is no built-in gap. Put margins on the components you
  pass.

Separator:

```ts
[
  {
    height: 1,
    width: '100%',
    backgroundColor: '#888888' + hexOpacity(0.5),
    marginVertical: relativeY(2),
  },
  separatorStyle,
];
```

- `separatorStyle` wins on every key. Separator colour is fixed grey and ignores
  `backgroundColor`.
- The default margin is `relativeY(2)`, a screen-relative value. A
  `marginVertical: 8` override is raw points.
- Separators render between options, never after the last. To remove them, pass
  `separatorStyle={{ height: 0, marginVertical: 0 }}` and space rows with
  per-option padding.

Units: `padding` and the other `LayoutProps` spacing values follow the
conventions of `@shaquillehinds/react-native-essentials` (screen-relative
numbers, which is why the default is `[2, 5]`). They are defined in essentials,
not in this package. Do not pass pixel-sized numbers such as `[12, 16]` to
`padding`. Follow the essentials rules file if it is installed.

## 7. Trigger children

- Children are wrapped in essentials' `Press` with `disableAnimation`. There is
  no press feedback on the trigger. Build feedback into the child if needed.
- Use a non-interactive child. A nested touchable competes with the wrapper for
  the touch and the menu may never open.
- The menu opens at the touch point (`pageX` / `pageY` of the press). It is not
  anchored to an edge of the trigger. A wide trigger opens the menu wherever the
  finger landed.
- One `MenuModal` holds one open state. In a list, each row's `MenuModal` is
  independent.

## 8. Rendering modes

`disablePortal` and `disableNativeModal` are forwarded untouched to `SpotModal`.
All fallback behaviour lives in `@shaquillehinds/react-native-spot-modal`.

- Default to no flags. Add `MenuModalPortalProvider` once at the app root if the
  app wants portal rendering.
- `MenuModalPortalProvider`, `useMenuModalPortal`, `useMenuModalPortalComponent`
  and `PortalItem` are renamed re-exports of spot-modal's
  `SpotModalPortalProvider`, `useSpotModalPortal`, `useSpotModalPortalComponent`
  and `PortalItem`. If the app already mounts `SpotModalPortalProvider`, do not
  add a second provider.
- Do not write code against the return value of `useMenuModalPortal()` from
  memory. Read spot-modal's types first.

## 9. API reference

Exports: `MenuModal` (named and default), `MenuModalPortalProvider`,
`useMenuModalPortal`, `useMenuModalPortalComponent`, and types `MenuModalProps`,
`MenuModalRef`, `MenuOption`, `MenuOptionInfo`, `MenuOptionPressInfo`,
`MenuOptionTitleTextProps`, `MenuOptionBodyTextProps`, `PortalItem`.

### `MenuModal` props

| Prop                         | Type                                     | Default     | Notes                                                                 |
| ---------------------------- | ---------------------------------------- | ----------- | --------------------------------------------------------------------- |
| `options`                    | `MenuOption[]`                           | required    |                                                                       |
| `backgroundColor`            | `string`                                 | required    | Container colour only                                                 |
| `children`                   | `ReactNode`                              |             | The trigger. Comes from `LayoutProps`                                 |
| `activateOn`                 | `'press' \| 'long-press'`                | `'press'`   |                                                                       |
| `onPress`                    | `() => void \| Promise<void>`            |             | Fires only when `activateOn="press"`. Not awaited                     |
| `onLongPress`                | `() => void \| Promise<void>`            |             | Fires only when `activateOn="long-press"`. Not awaited                |
| `disableDismissOnPress`      | `boolean`                                | `undefined` | Default for every option. An explicit option-level value overrides it |
| `separatorStyle`             | `ViewStyle`                              |             | Merged last                                                           |
| `disablePortal`              | `boolean`                                | `undefined` | Forwarded to `SpotModal`                                              |
| `disableNativeModal`         | `boolean`                                | `undefined` | Forwarded to `SpotModal`                                              |
| `refMenuModal`               | `MutableRefObject<MenuModalRef \| null>` |             | `open({ pageX, pageY })`, `close()`. See rule 4                       |
| `scrollable`                 | `boolean`                                |             | From `LayoutProps`. Also sets `overflow: 'hidden'`                    |
| `padding`                    | `LayoutProps['padding']`                 | `[2, 5]`    | Menu container                                                        |
| `style`                      | `LayoutProps['style']`                   |             | Menu container. Wins over built-in radius and colour                  |
| `...LayoutProps<Scrollable>` |                                          |             | Menu container                                                        |

### `MenuOption`

| Key                           | Type                                                   | Notes                                                                                  |
| ----------------------------- | ------------------------------------------------------ | -------------------------------------------------------------------------------------- |
| `title`                       | `string`                                               | required. Part of the key fallback                                                     |
| `id`                          | `string`                                               | React key when truthy. Returned to handlers                                            |
| `subTitle`                    | `string`                                               | Hidden when falsy                                                                      |
| `leftComponent`               | `ReactNode`                                            | Before the text block                                                                  |
| `rightComponent`              | `ReactNode`                                            | After the text block                                                                   |
| `onOptionPress`               | `(info: MenuOptionPressInfo) => void \| Promise<void>` | Without it, press does nothing                                                         |
| `onOptionLongPress`           | `(info: MenuOptionPressInfo) => void \| Promise<void>` | Same dismiss logic as press                                                            |
| `disableDismissOnOptionPress` | `boolean`                                              | Overrides the menu-level flag. `true` keeps open, `false` closes. Press and long-press |
| `titleProps`                  | `MenuOptionTitleTextProps`                             | `BaseTextProps` + `fontSize: 'titleS' \| 'titleL'`                                     |
| `subTitleProps`               | `MenuOptionBodyTextProps`                              | `BaseTextProps` + `fontSize: 'bodyS' \| 'bodyL'`                                       |
| `...LayoutProps`              |                                                        | Row container. Defaults `flexDirection="row"`, `center`                                |

Handler argument: `MenuOptionPressInfo`, which is
`MenuOptionInfo & { index: number; dismiss: () => void }`. `MenuOptionInfo` alone
is only `{ id?, title, subTitle? }`.

```tsx
// ❌ does not compile. dismiss is not on MenuOptionInfo
const onEdit = (info: MenuOptionInfo) => info.dismiss();

// ✅
import type { MenuOptionPressInfo } from '@shaquillehinds/react-native-menu-modal';
const onEdit = ({ id, dismiss }: MenuOptionPressInfo) => {};
```

### `MenuModalRef`

`open({ pageX, pageY })` and `close()`. See rule 4.

## Review checklist

- [ ] `backgroundColor` and `options` present on every `MenuModal`
- [ ] No `style` or layout props on `MenuModal` that were meant for the trigger
- [ ] Trigger child is non-interactive
- [ ] Every option has `onOptionPress` or `onOptionLongPress`
- [ ] Every generated or dynamic option has a stable `id`
- [ ] Under menu-level `disableDismissOnPress`, options meant to close set `disableDismissOnOptionPress: false` or call `dismiss()`
- [ ] Every option that awaits before closing sets `disableDismissOnOptionPress` and calls `dismiss()` in `finally`
- [ ] Async handlers catch their own errors
- [ ] `onPress` / `onLongPress` match the `activateOn` mode
- [ ] Radius, overflow and colour overrides go through `style`
- [ ] Dark menus set `titleProps.customColor`
- [ ] Option layout props use object syntax (`padding: [...]`)
- [ ] Handler parameters typed as `MenuOptionPressInfo`, not `MenuOptionInfo`
- [ ] Ref passed as `refMenuModal`, created with `useRef<MenuModalRef | null>(null)`, called through `?.`, and `open()` always given `{ pageX, pageY }`
- [ ] No invented props (`disabled`, `visible`, `onClose`, `triggerStyle`, ...)
- [ ] At most one portal provider at the root
