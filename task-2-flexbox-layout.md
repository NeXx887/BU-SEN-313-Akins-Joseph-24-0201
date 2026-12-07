2. Flexbox layout challenge
Question:
Recreate a provided (Midsemester) screenshot's layout (a header, a scrollable body, and a fixed footer) using only Flexbox properties.


Answer:
// FlexLayoutScreen.tsx
import { FlatList, SafeAreaView, Text, View } from 'react-native';

const BODY_ITEMS = Array.from({ length: 50 }, (_, i) => ({
  id: String(i),
  label: `Body item ${i + 1}`,
}));

export default function FlexLayoutScreen() {
  return (
    <SafeAreaView style={{ flex: 1, backgroundColor: '#f5f5f5' }}>
      {/* Header: fixed height */}
      <View
        style={{
          height: 56,
          backgroundColor: '#1d4ed8',
          justifyContent: 'center',
          alignItems: 'center',
        }}
      >
        <Text style={{ color: '#fff', fontSize: 18, fontWeight: '600' }}>
          Header
        </Text>
      </View>

      {/* Body: flex:1 absorbs remaining space; scrolls internally */}
      <View style={{ flex: 1 }}>
        <FlatList
          data={BODY_ITEMS}
          keyExtractor={(item) => item.id}
          contentContainerStyle={{ paddingVertical: 8 }}
          renderItem={({ item }) => (
            <View
              style={{
                paddingVertical: 14,
                paddingHorizontal: 16,
                backgroundColor: '#fff',
                marginBottom: 1,
              }}
            >
              <Text>{item.label}</Text>
            </View>
          )}
        />
      </View>

      {/* Footer: fixed height, pushed to bottom by body's flex:1 */}
      <View
        style={{
          height: 60,
          backgroundColor: '#fff',
          borderTopWidth: 0.5,
          borderTopColor: '#ddd',
          justifyContent: 'center',
          alignItems: 'center',
        }}
      >
        <Text style={{ color: '#1d4ed8', fontWeight: '600' }}>Fixed Footer</Text>
      </View>
    </SafeAreaView>
  );
}

 
