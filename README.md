# @shaquillehinds/react-native-menu-modal

[![npm version](https://img.shields.io/npm/v/@shaquillehinds/react-native-menu-modal.svg)](https://www.npmjs.com/package/@shaquillehinds/react-native-menu-modal)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

<img src="https://raw.githubusercontent.com/shaquillehinds/react-native-menu-modal/master/assets/menumodal.gif" alt="example" height="500"/>

A context menu for React Native that opens at the point the user touched. Wrap
any element in `MenuModal`, pass an array of options, and a press or long-press
on that element opens the menu at the touch coordinates.

Positioning, the backdrop, portal rendering and the native modal fallback are
handled by
[`@shaquillehinds/react-native-spot-modal`](https://www.npmjs.com/package/@shaquillehinds/react-native-spot-modal).
Layout and text primitives come from
[`@shaquillehinds/react-native-essentials`](https://www.npmjs.com/package/@shaquillehinds/react-native-essentials).

## Table of contents

- [Installation](#installation)
- [Setup](#setup)
- [Quick start](#quick-start)
- [How it is built](#how-it-is-built)
- [Options](#options)
- [Dismissing](#dismissing)
- [Activation and trigger callbacks](#activation-and-trigger-callbacks)
- [The trigger](#the-trigger)
- [Imperative control](#imperative-control)
- [Styling](#styling)
- [Scrollable menus](#scrollable-menus)
- [Rendering modes](#rendering-modes)
- [Portal re-exports](#portal-re-exports)
- [API reference](#api-reference)
- [Recipes](#recipes)
- [Troubleshooting](#troubleshooting)
- [Known issues](#known-issues)
- [AI agent rules](#ai-agent-rules)
- [License](#license)

---

## Installation

```sh
npm install @shaquillehinds/react-native-menu-modal
```

The source imports from these packages at runtime:

```sh
npm install @shaquillehinds/react-native-spot-modal @shaquillehinds/react-native-essentials react-native-reanimated react-native-gesture-handler
```

`react-native-essentials` is imported directly by `MenuModal` (`Layout`, `Press`,
`Title`, `Body`, `hexOpacity`, `useDeviceOrientation`). Check whether your
package manager installed it for you. If it is declared as a peer dependency you
need to add it yourself.

Finish the setup for
[react-native-reanimated](https://docs.swmansion.com/react-native-reanimated/docs/fundamentals/getting-started/)
and
[react-native-gesture-handler](https://docs.swmansion.com/react-native-gesture-handler/docs/fundamentals/installation)
as their docs describe.

## Setup

No provider is required. Without one, `SpotModal` chooses its own fallback
rendering.

To render menus in a portal layer, mount the provider once near the root:

```tsx
import { MenuModalPortalProvider } from '@shaquillehinds/react-native-menu-modal';

export default function App() {
  return (
    <MenuModalPortalProvider>
      <NavigationContainer>{/* navigators */}</NavigationContainer>
    </MenuModalPortalProvider>
  );
}
```

With Expo Router, put it in `app/_layout.tsx` around `<Stack />`.

`MenuModalPortalProvider` is spot-modal's `SpotModalPortalProvider` under another
name. If your app already mounts `SpotModalPortalProvider`, you do not need this
one as well.

## Quick start

```tsx
import { MenuModal } from '@shaquillehinds/react-native-menu-modal';
import { Text } from 'react-native';

export function RowMenu() {
  return (
    <MenuModal
      backgroundColor="#ffffff"
      options={[
        { id: 'edit', title: 'Edit', onOptionPress: () => console.log('edit') },
        {
          id: 'share',
          title: 'Share',
          onOptionPress: () => console.log('share'),
        },
        {
          id: 'delete',
          title: 'Delete',
          subTitle: 'Cannot be undone',
          onOptionPress: () => console.log('delete'),
        },
      ]}
    >
      <Text>Press me</Text>
    </MenuModal>
  );
}
```

`backgroundColor` and `options` are required. `MenuModal` is available as a named
export and as the default export.

## How it is built

`MenuModal` renders a fragment with two siblings:

```tsx
<>
  <Press disableAnimation stopPropagation onPress|onLongPress={open}>
    {children}
  </Press>
  <SpotModal pageX pageY showModal setShowModal disableNativeModal disablePortal>
    <Layout padding={[2, 5]} {...restProps} style={[containerStyle, restProps.style]}>
      {options.map(renderOption)}
    </Layout>
  </SpotModal>
</>
```

Three things follow from this shape, and most of the traps in this package come
from them:

1. Every prop you pass to `MenuModal` beyond the named ones goes to the inner
   `Layout`, which is the menu container. Nothing styles the trigger wrapper.
2. Open state is internal (`useState`). There is no `visible` prop. Outside
   control goes through [`refMenuModal`](#imperative-control).
3. The coordinates passed to `SpotModal` are the `pageX` / `pageY` of the touch.
   The menu is placed relative to the finger, not to the trigger's bounds.

## Options

Each entry in `options` is a `MenuOption`:

```ts
type MenuOption = {
  title: string;
  id?: string;
  subTitle?: string;
  leftComponent?: React.ReactNode;
  rightComponent?: React.ReactNode;
  titleProps?: MenuOptionTitleTextProps;
  subTitleProps?: MenuOptionBodyTextProps;
  onOptionPress?: (info: MenuOptionPressInfo) => void | Promise<void>;
  onOptionLongPress?: (info: MenuOptionPressInfo) => void | Promise<void>;
  disableDismissOnOptionPress?: boolean;
} & LayoutProps;
```

**Handlers.** The handler argument is `MenuOptionPressInfo`:

```ts
type MenuOptionPressInfo = {
  id?: string;
  title: string;
  subTitle?: string;
  index: number;
  dismiss: () => void;
};
```

Use it to type standalone handlers:

```ts
import type { MenuOptionPressInfo } from '@shaquillehinds/react-native-menu-modal';

const handleEdit = ({ id, dismiss }: MenuOptionPressInfo) => {};
```

`MenuOptionInfo` is the smaller `{ id?, title, subTitle? }` shape without
`index` and `dismiss`.

**An option without a handler is inert.** If `onOptionPress` is missing, the
row's `onPress` is `undefined`. Pressing it does nothing and does not close the
menu. The same applies to `onOptionLongPress`. There is no `disabled` prop. To
hide an option, leave it out of the array.

**Keys.** The React key for each row is `id`. When `id` is missing or empty, the
key falls back to the title plus the index. That fallback is safe for static
menus. For options generated from data, set a stable `id` so rows keep their
identity when the list changes.

**Layout.** Each row is a `Layout` with `flexDirection="row"` and `center` as
defaults. Any other key on the option object is forwarded to that `Layout`, so
an option accepts `padding`, `style` and the rest of `LayoutProps`. Inside the
row the order is `leftComponent`, a `View` holding the title and subtitle, then
`rightComponent`. There is no gap between them. Add margins to the components
you pass in.

Rows have no padding of their own. The space you see between rows is the
separator's vertical margin, and that margin does not respond to touches. Add
per-option `padding` if the touch target feels small.

**Subtitle.** Rendered only when `subTitle` is truthy.

## Dismissing

When an option with a handler is pressed, this runs:

```ts
const keepOpen = disableDismissOnOptionPress ?? disableDismissOnPress ?? false;
if (!keepOpen) setShow(false);
handler({ index, title, subTitle, id, dismiss });
```

`disableDismissOnPress` on the menu is the default for every option.
`disableDismissOnOptionPress` on an option overrides it in either direction.

| `disableDismissOnPress` on the menu | `disableDismissOnOptionPress` on the option | Result                             |
| ----------------------------------- | ------------------------------------------- | ---------------------------------- |
| unset                               | unset                                       | Menu closes, then the handler runs |
| unset                               | `true`                                      | Menu stays open                    |
| `true`                              | unset                                       | Menu stays open                    |
| `true`                              | `true`                                      | Menu stays open                    |
| `true`                              | `false`                                     | Menu closes, then the handler runs |

Points to keep in mind:

- When the menu auto-dismisses, the close is requested before your handler is
  called. Calling `dismiss()` there has no further effect.
- When the menu stays open, the handler is responsible for calling `dismiss()`.
- The handler's return value is ignored. Promises are not awaited and rejections
  are not caught. Handle errors inside the handler.
- `onOptionLongPress` follows the same logic, and `disableDismissOnOptionPress`
  applies to it too.
- Pressing outside the menu is handled by `SpotModal` through `setShowModal`.
  `MenuModal` exposes no callback for it.

To keep the menu open while async work runs:

```tsx
{
  id: 'save',
  title: 'Save',
  disableDismissOnOptionPress: true,
  onOptionPress: async ({ dismiss }) => {
    try {
      await saveData();
    } catch (e) {
      reportError(e);
    } finally {
      dismiss();
    }
  },
}
```

## Activation and trigger callbacks

`activateOn` is `'press'` (default) or `'long-press'`. Only the matching handler
is attached to the trigger:

| `activateOn`   | `onPress` prop              | `onLongPress` prop          |
| -------------- | --------------------------- | --------------------------- |
| `'press'`      | Called, then the menu opens | Never called                |
| `'long-press'` | Never called                | Called, then the menu opens |

Both callbacks take no arguments and are not awaited. The menu opens immediately
after the callback is invoked. A callback cannot prevent the menu from opening.

```tsx
<MenuModal
  activateOn="long-press"
  onLongPress={() => Haptics.impactAsync()}
  backgroundColor="#1a1a1a"
  options={options}
>
  <MessageBubble />
</MenuModal>
```

The long-press duration is defined by essentials' `Press`.

## The trigger

`children` is wrapped in essentials' `Press` with `disableAnimation` and
`stopPropagation`.

- The wrapper has no style prop. `style`, `padding`, `width`, `flex` and every
  other layout prop on `MenuModal` go to the menu container. Size and position
  the trigger with a parent `View` or inside the child.
- The wrapper sizes to its content. A child with `flex: 1` has no flex parent to
  grow into. Give the child explicit dimensions.
- There is no press feedback, because `disableAnimation` is set.
- Use a non-interactive child such as `Text`, `View` or an icon. A `Button` or
  `Pressable` child handles the touch itself, and the menu may not open.
- `MenuModal` returns a fragment. Inside a parent that uses `gap` or
  `justifyContent: 'space-between'`, wrap `MenuModal` in a `View` so the
  `SpotModal` sibling is not counted as a layout child.

## Imperative control

Pass a ref through `refMenuModal` to open and close the menu from outside.

```tsx
import { useRef } from 'react';
import {
  MenuModal,
  type MenuModalRef,
} from '@shaquillehinds/react-native-menu-modal';

function Toolbar() {
  const menuRef = useRef<MenuModalRef | null>(null);

  return (
    <>
      <Pressable
        onPress={(e) =>
          menuRef.current?.open({
            pageX: e.nativeEvent.pageX,
            pageY: e.nativeEvent.pageY,
          })
        }
      >
        <Text>More</Text>
      </Pressable>

      <MenuModal
        refMenuModal={menuRef}
        backgroundColor="#ffffff"
        options={options}
      />
    </>
  );
}
```

| Method                   | Behaviour                                                   |
| ------------------------ | ----------------------------------------------------------- |
| `open({ pageX, pageY })` | Opens the menu at those page coordinates. Both are required |
| `close()`                | Closes the menu                                             |

- The prop is `refMenuModal`. `MenuModal` is a function component without
  `forwardRef`, so `ref` does nothing.
- `open()` does not call the `onPress` or `onLongPress` props.
- Supplying a ref does not disable the trigger. If `MenuModal` has children, a
  press on them still opens the menu. Render it without children for a menu that
  only opens from the ref.
- `ref.current` is `null` before mount. Call through `?.`.
- To anchor the menu to a view instead of a touch, measure the view with
  `measureInWindow` and pass the result as `pageX` / `pageY`.

## Styling

### Menu container

```tsx
<Layout padding={[2, 5]} {...props} style={[containerStyle, props.style]} />
```

`containerStyle` is
`{ borderRadius: 15, backgroundColor, overflow: scrollable ? 'hidden' : undefined }`.

| What                  | How to change it                 | Why                                            |
| --------------------- | -------------------------------- | ---------------------------------------------- |
| Padding               | `padding` prop                   | The default sits before the prop spread        |
| Border radius         | `style={{ borderRadius: 20 }}`   | `style` is last in the array and wins          |
| Background            | `backgroundColor` prop           | Required. `style.backgroundColor` overrides it |
| Clipping              | `style={{ overflow: 'hidden' }}` | Only set automatically when `scrollable`       |
| Width, shadow, border | `style` or `LayoutProps`         |                                                |

Spacing values on `Layout` use essentials' screen-relative units. The default
`[2, 5]` is in those units. Check the essentials docs before passing numbers
sized for pixels.

`backgroundColor` does not affect text or separator colours. For a dark menu,
set `titleProps.customColor` on each option.

If options have their own background colour and the menu is not scrollable, add
`overflow: 'hidden'` so the rows respect the rounded corners.

### Text

| Element  | Rendered as                                                        | Defaults from this package      |
| -------- | ------------------------------------------------------------------ | ------------------------------- |
| Title    | `<Title {...titleProps}>`                                          | None                            |
| Subtitle | `<Body customColor="#888888" fontSize="bodyL" {...subTitleProps}>` | Grey, `bodyL`. Both overridable |

`titleProps.fontSize` accepts `'titleS' | 'titleL'`. `subTitleProps.fontSize`
accepts `'bodyS' | 'bodyL'`. Everything else comes from essentials'
`BaseTextProps`.

### Separators

A separator is drawn between options and never after the last one:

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

`separatorStyle` is merged last, so any key you pass wins. The default margin is
screen-relative and recalculates with orientation. A numeric override is raw
points.

To remove separators:

```tsx
separatorStyle={{ height: 0, marginVertical: 0 }}
```

Then give each option `padding` so rows still have spacing.

## Scrollable menus

`scrollable` and the props that go with it come from essentials' `LayoutProps`.
`MenuModal` forwards them and adds `overflow: 'hidden'` to the container when
`scrollable` is truthy.

```tsx
<MenuModal
  backgroundColor="#ffffff"
  scrollable
  style={{ maxHeight: 300 }}
  options={items.map((item) => ({
    id: item.id,
    title: item.name,
    onOptionPress: () => select(item),
  }))}
>
  <Text>Choose</Text>
</MenuModal>
```

Whether `LayoutProps` has its own `maxHeight` prop could not be checked from
this package's source, so the example above uses `style`. If the height cap does not apply in scrollable mode,
check how essentials' `Layout` routes `style` when `scrollable` is set.

`MenuModalProps` is generic over `Scrollable` so that `LayoutProps<Scrollable>`
can expose scroll-specific props. See the essentials docs for that set.

## Rendering modes

`disablePortal` and `disableNativeModal` are passed straight to `SpotModal`.
`MenuModal` adds no logic of its own. As described by spot-modal:

| Flags                  | Rendering                          |
| ---------------------- | ---------------------------------- |
| none, provider mounted | Portal layer                       |
| none, no provider      | React Native `Modal`               |
| `disablePortal`        | Skips the portal                   |
| `disableNativeModal`   | Skips the native `Modal`           |
| both                   | Inline, inside the parent's bounds |

This table was not verified against spot-modal's source for this document. Confirm in the spot-modal docs before
depending on a specific fallback.

## Portal re-exports

| Export here                   | Original in spot-modal        |
| ----------------------------- | ----------------------------- |
| `MenuModalPortalProvider`     | `SpotModalPortalProvider`     |
| `useMenuModalPortal`          | `useSpotModalPortal`          |
| `useMenuModalPortalComponent` | `useSpotModalPortalComponent` |
| `PortalItem` (type)           | `PortalItem`                  |

These are aliases with no added behaviour. For their signatures, read the
spot-modal documentation.

## API reference

### Exports

| Export                        | Kind                         |
| ----------------------------- | ---------------------------- |
| `MenuModal`                   | Component. Named and default |
| `MenuModalPortalProvider`     | Component                    |
| `useMenuModalPortal`          | Hook                         |
| `useMenuModalPortalComponent` | Hook                         |
| `MenuModalProps<Scrollable>`  | Type                         |
| `MenuModalRef`                | Type                         |
| `MenuOption`                  | Type                         |
| `MenuOptionInfo`              | Type                         |
| `MenuOptionPressInfo`         | Type                         |
| `MenuOptionTitleTextProps`    | Type                         |
| `MenuOptionBodyTextProps`     | Type                         |
| `PortalItem`                  | Type                         |

### `MenuModal` props

| Prop                         | Type                                           | Default   | Description                                                                         |
| ---------------------------- | ---------------------------------------------- | --------- | ----------------------------------------------------------------------------------- |
| `options`                    | `MenuOption[]`                                 | required  | Menu rows                                                                           |
| `backgroundColor`            | `string`                                       | required  | Menu container colour                                                               |
| `children`                   | `ReactNode`                                    |           | The trigger                                                                         |
| `activateOn`                 | `'press' \| 'long-press'`                      | `'press'` | Gesture that opens the menu                                                         |
| `onPress`                    | `() => void \| Promise<void>`                  |           | Called before opening. Only with `activateOn="press"`                               |
| `onLongPress`                | `() => void \| Promise<void>`                  |           | Called before opening. Only with `activateOn="long-press"`                          |
| `disableDismissOnPress`      | `boolean`                                      |           | Default for all options. An option-level `disableDismissOnOptionPress` overrides it |
| `separatorStyle`             | `ViewStyle`                                    |           | Merged over the default separator style                                             |
| `disablePortal`              | `boolean`                                      |           | Forwarded to `SpotModal`                                                            |
| `disableNativeModal`         | `boolean`                                      |           | Forwarded to `SpotModal`                                                            |
| `refMenuModal`               | `React.MutableRefObject<MenuModalRef \| null>` |           | Imperative `open` / `close`. See [Imperative control](#imperative-control)          |
| `padding`                    | `LayoutProps['padding']`                       | `[2, 5]`  | Menu container padding                                                              |
| `style`                      | `LayoutProps['style']`                         |           | Menu container style. Overrides radius, colour, overflow                            |
| `scrollable`                 | `boolean`                                      |           | Scrollable container. Adds `overflow: 'hidden'`                                     |
| `...LayoutProps<Scrollable>` |                                                |           | Forwarded to the menu container                                                     |

### `MenuOption`

| Key                           | Type                                                   | Description                                                                                        |
| ----------------------------- | ------------------------------------------------------ | -------------------------------------------------------------------------------------------------- |
| `title`                       | `string`                                               | Required                                                                                           |
| `id`                          | `string`                                               | React key and identifier returned to handlers. Falls back to title plus index                      |
| `subTitle`                    | `string`                                               | Second line. Hidden when falsy                                                                     |
| `leftComponent`               | `ReactNode`                                            | Rendered before the text                                                                           |
| `rightComponent`              | `ReactNode`                                            | Rendered after the text                                                                            |
| `onOptionPress`               | `(info: MenuOptionPressInfo) => void \| Promise<void>` | Press handler. Without it the row ignores presses                                                  |
| `onOptionLongPress`           | `(info: MenuOptionPressInfo) => void \| Promise<void>` | Long-press handler                                                                                 |
| `disableDismissOnOptionPress` | `boolean`                                              | `true` keeps the menu open, `false` closes it. Overrides the menu-level flag. Press and long-press |
| `titleProps`                  | `MenuOptionTitleTextProps`                             | Props for the title                                                                                |
| `subTitleProps`               | `MenuOptionBodyTextProps`                              | Props for the subtitle                                                                             |
| `...LayoutProps`              |                                                        | Forwarded to the row. Defaults: `flexDirection="row"`, `center`                                    |

### `MenuOptionInfo` and `MenuOptionPressInfo`

```ts
type MenuOptionInfo = { id?: string; title: string; subTitle?: string };

type MenuOptionPressInfo = MenuOptionInfo & {
  index: number;
  dismiss: () => void;
};
```

### `MenuModalRef`

```ts
type MenuModalRef = {
  open: (props: { pageX: number; pageY: number }) => void;
  close: () => void;
};
```

See [Imperative control](#imperative-control).

## Recipes

### Overflow menu on a list row

```tsx
function FileRow({ file }: { file: File }) {
  return (
    <View style={styles.row}>
      <Text style={styles.name}>{file.name}</Text>
      <MenuModal
        backgroundColor="#ffffff"
        options={[
          { id: 'rename', title: 'Rename', onOptionPress: () => rename(file) },
          { id: 'delete', title: 'Delete', onOptionPress: () => remove(file) },
        ]}
      >
        <View style={styles.iconHitArea}>
          <Feather name="more-vertical" size={20} />
        </View>
      </MenuModal>
    </View>
  );
}
```

The hit area is sized by the child `View`, because the trigger wrapper cannot be
styled.

### Long-press on a message

```tsx
<MenuModal
  activateOn="long-press"
  onLongPress={() => Haptics.selectionAsync()}
  backgroundColor="#1a1a1a"
  options={[
    {
      id: 'copy',
      title: 'Copy',
      titleProps: { customColor: '#fff' },
      onOptionPress: copy,
    },
    {
      id: 'reply',
      title: 'Reply',
      titleProps: { customColor: '#fff' },
      onOptionPress: reply,
    },
  ]}
>
  <MessageBubble message={message} />
</MenuModal>
```

### Icons and a trailing label

```tsx
{
  id: 'favorite',
  title: 'Add to Favorites',
  leftComponent: <Feather name="star" size={20} style={{ marginRight: 12 }} />,
  rightComponent: <Text style={{ marginLeft: 16, color: '#888' }}>⌘F</Text>,
  onOptionPress: favorite,
}
```

### Toggle list that stays open

```tsx
<MenuModal
  backgroundColor="#ffffff"
  disableDismissOnPress
  options={[
    ...filters.map((f) => ({
      id: f.key,
      title: f.label,
      rightComponent: active[f.key] ? <Check /> : null,
      onOptionPress: () => toggle(f.key),
    })),
    {
      id: 'done',
      title: 'Done',
      disableDismissOnOptionPress: false,
      onOptionPress: applyFilters,
    },
  ]}
>
  <Text>Filters</Text>
</MenuModal>
```

The menu-level flag keeps every toggle open. `Done` opts back in with an explicit
`false`.

### Close the menu when the screen loses focus

```tsx
const menuRef = useRef<MenuModalRef | null>(null);

useFocusEffect(useCallback(() => () => menuRef.current?.close(), []));

<MenuModal refMenuModal={menuRef} backgroundColor="#ffffff" options={options}>
  <Text>Options</Text>
</MenuModal>;
```

### Conditional options

```tsx
options={[
  { id: 'view', title: 'View', onOptionPress: view },
  ...(isAdmin ? [{ id: 'delete', title: 'Delete', onOptionPress: remove }] : []),
]}
```

### Theme-aware text

```tsx
const textColor = isDark ? '#ffffff' : '#000000';

options={baseOptions.map((opt) => ({
  ...opt,
  titleProps: { ...opt.titleProps, customColor: textColor },
}))}
```

Spread the existing `titleProps` first. Replacing the object drops any
`fontSize` the option already set.

## Troubleshooting

| Symptom                                                                             | Cause                                                     | Fix                                                                          |
| ----------------------------------------------------------------------------------- | --------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `style={{ flex: 1 }}` or `padding` on `MenuModal` changed the menu, not the trigger | All layout props go to the menu container                 | Style a parent `View` or the child                                           |
| Pressing an option does nothing and the menu stays open                             | The option has no `onOptionPress`                         | Add a handler                                                                |
| With `disableDismissOnPress`, an option without the per-option flag stays open      | An unset option flag inherits the menu-level value        | Set `disableDismissOnOptionPress: false` on that option, or call `dismiss()` |
| The menu closes before async work finishes, and `dismiss()` does nothing            | Auto-dismiss runs before the handler                      | Set `disableDismissOnOptionPress` and call `dismiss()` when done             |
| Unhandled promise rejection from an option                                          | Handler promises are not awaited or caught                | `try/catch` inside the handler                                               |
| `onLongPress` never fires                                                           | It is only attached when `activateOn="long-press"`        | Set `activateOn`, or use `onPress`                                           |
| `onPress` never fires                                                               | `activateOn="long-press"` is set                          | Use `onLongPress`                                                            |
| Need to stop the menu opening from `onPress`                                        | The callback cannot cancel the open                       | Render the child without `MenuModal` when the menu should be unavailable     |
| `Property 'dismiss' does not exist on type 'MenuOptionInfo'`                        | `MenuOptionInfo` omits `index` and `dismiss`              | Type the handler with `MenuOptionPressInfo`                                  |
| Option backgrounds show square corners                                              | `overflow: 'hidden'` is only applied when `scrollable`    | `style={{ overflow: 'hidden' }}`                                             |
| `borderRadius={20}` has no visible effect                                           | The built-in `borderRadius: 15` is in the `style` array   | `style={{ borderRadius: 20 }}`                                               |
| Title is unreadable on a dark menu                                                  | `backgroundColor` does not set text colour                | `titleProps: { customColor }`                                                |
| Menu padding is enormous                                                            | Pixel-sized numbers passed to a screen-relative `padding` | Use essentials' units. Default is `[2, 5]`                                   |
| Icon touches the title                                                              | No gap between `leftComponent`, text and `rightComponent` | Add margin to the component                                                  |
| Rows are hard to tap                                                                | Rows have no padding. Separator margins are not touchable | Add per-option `padding`                                                     |
| `ref={menuRef}` on `MenuModal` leaves `current` as `null`                           | The component does not forward `ref`                      | Use `refMenuModal`                                                           |
| `open()` throws or the menu appears at the top-left                                 | `open` needs `{ pageX, pageY }`                           | Pass coordinates from a press event or `measureInWindow`                     |
| `onPress` is not called when opening through the ref                                | `open()` bypasses the trigger callbacks                   | Call your callback yourself before `open()`                                  |
| Using a ref, but pressing the children still opens the menu                         | A ref does not disable the trigger                        | Render `MenuModal` without children                                          |
| Option rows lose state or animate oddly when the list changes                       | Without `id`, the key is title plus index                 | Set a stable `id`                                                            |
| The menu opens where the finger landed, not under the button                        | Coordinates are the touch's `pageX` / `pageY`             | Expected behaviour. Keep the trigger small if anchoring matters              |
| Trigger is a `Button` and the menu does not open                                    | The child handles the touch                               | Use a non-interactive child                                                  |
| Parent row press does not fire when the trigger is tapped                           | Trigger `Press` sets `stopPropagation`                    | Expected behaviour                                                           |
| Parent `gap` or `space-between` spacing is off                                      | `MenuModal` returns a fragment with two children          | Wrap `MenuModal` in a `View`                                                 |

## Known issues

No open bugs in this version.

Limitations that are by design today:

- The trigger wrapper cannot be styled, and children always open the menu. There
  is no `activateOn="none"`.
- Options cannot be disabled. Leave them out of the array.
- There are no `onOpen` / `onClose` callbacks, and a backdrop dismiss is not
  reported.
- Option handler promises are not awaited or caught.
- `open()` takes raw page coordinates. There is no anchor-to-view mode.

---

## AI agent rules

The package ships a rules file written for AI coding agents (Claude Code, Cursor,
Codex, Copilot, etc.) at `rules/AGENT_RULES.md`. It tells an agent that
layout props on `MenuModal` style the menu and never the trigger, how the two
dismiss flags combine and when `dismiss()` is a no-op, how `refMenuModal` behaves,
and it lists every prop and option key so it cannot invent APIs such as `disabled`
or `onClose`. Point your
agent at it with any of the following.

**Copy it into your project (recommended)**

```sh
npx rnmm-rules            # writes ./AGENTS.md
npx rnmm-rules cursor     # writes ./.cursor/rules/react-native-menu-modal.mdc (alwaysApply)
npx rnmm-rules claude     # writes ./.claude/rules/react-native-menu-modal.md
npx rnmm-rules codex      # writes ./.codex/rules/react-native-menu-modal.md
npx rnmm-rules copilot    # writes ./.github/instructions/react-native-menu-modal.instructions.md
npx rnmm-rules windsurf   # writes ./.windsurf/rules/react-native-menu-modal.md
npx rnmm-rules docs/ai/menu-modal.md   # custom path
```

Add `--force` to overwrite an existing file. `--print` writes the rules to stdout
instead of to disk. Re-run after upgrading the package to pick up rule changes.

**Reference it without copying (Claude Code)**

`CLAUDE.md` supports `@path` imports, so a single line keeps the rules in sync with
the installed version:

```md
# CLAUDE.md

@node_modules/@shaquillehinds/react-native-menu-modal/rules/AGENT_RULES.md
```

**Reference it from a generic `AGENTS.md`**

```md
Before writing any context menu, read and follow
node_modules/@shaquillehinds/react-native-menu-modal/rules/AGENT_RULES.md.
```

---

## License

MIT © [Shaquille Hinds](https://github.com/shaquillehinds)
