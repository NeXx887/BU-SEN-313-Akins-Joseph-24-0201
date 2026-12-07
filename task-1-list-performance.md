1. List performance
Question:
Render a list of 1,000 items using both ScrollView and FlatList, and compare scroll performance (use React Native's Performance Monitor or your device's frame rate overlay).
Answer:
const ITEMS = Array.from({ length: 1000 }, (_, i) => ({
  id: String(i),
  label: `Item ${i + 1}`,
}));
const ITEM_HEIGHT = 64;

// ScrollViewBad.tsx
import { ScrollView, Text, View, StyleSheet } from 'react-native';

export default function ScrollViewBad() {
  return (
    <ScrollView>
      {ITEMS.map((item) => (
        <View key={item.id} style={styles.row}>
          <Text>{item.label}</Text>
        </View>
      ))}
    </ScrollView>
  );
}

const styles = StyleSheet.create({
  row: {
    height: ITEM_HEIGHT,
    justifyContent: 'center',
    paddingHorizontal: 16,
    borderBottomWidth: StyleSheet.hairlineWidth,
  },
});

// FlatListGood.tsx
import { FlatList, Text, View, StyleSheet } from 'react-native';

export default function FlatListGood() {
  return (
    <FlatList
      data={ITEMS}
      keyExtractor={(item) => item.id}
      getItemLayout={(_, index) => ({
        length: ITEM_HEIGHT,
        offset: ITEM_HEIGHT * index,
        index,
      })}
      maxToRenderPerBatch={10}
      windowSize={5}
      initialNumToRender={10}
      renderItem={({ item }) => (
        <View style={styles.row}>
          <Text>{item.label}</Text>
        </View>
      )}
    />
  );
}

const styles = StyleSheet.create({
  row: {
    height: ITEM_HEIGHT,
    justifyContent: 'center',
    paddingHorizontal: 16,
    borderBottomWidth: StyleSheet.hairlineWidth,
  },
});
